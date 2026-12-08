---
layout: post
title: Where Do LLMs Dump Their Attention - Hunting Attention Sinks and Massive Activations
description: I probe GPT-2 layer by layer to find the tokens that soak up attention and the huge outlier activations that make INT8 quantization painful.
date: 2026-12-08 08:06:57 +0200
categories:
- Machine Learning & AI
tags:
- transformers
- attention
- quantization
- interpretability
- pytorch
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='nMSAc1byajA' %}

<!-- /autoblogger:video -->

{% raw %}
While working on QuantOptima I kept hitting the same wall: **outliers**. A few values in a tensor would be hundreds of times bigger than everything around them. The quantization scale would stretch to fit them, and the rest of the numbers would get rounded into mush. In my CNN those outliers were in the weights, where at least they stay put. Then I started reading about quantizing *activations* in transformers, and the papers kept describing something stranger. In the residual stream, a few specific channels on a few specific tokens light up with values far bigger than anything else in the model.

At the same time, a different set of papers talked about "attention sinks": tokens that get a big share of the attention from almost every head, even though they carry almost no meaning. Usually that's the very first token.

Two weird phenomena, both sitting on the first few tokens. That's too suspicious to be a coincidence. So I loaded a small model and went looking for both of them, layer by layer, to see whether they're actually the same thing.

---

## 1. Softmax Has to Put the Attention Somewhere

Before writing any code, here's the bit of math that explains why sinks should exist at all.

For a query at position $i$, a causal attention head computes scores against every key $j \le i$ and turns them into weights with softmax:

$$a_{ij} = \frac{e^{q_i \cdot k_j / \sqrt{d}}}{\sum_{t \le i} e^{q_i \cdot k_t / \sqrt{d}}}, \qquad \sum_{j \le i} a_{ij} = 1$$

That constraint on the right is the important part. **A head cannot decide to attend to nothing.** The weights always sum to 1. But plenty of heads are specialists: a head that tracks matching brackets has nothing useful to do on a token that isn't a bracket. It still has to spend its full budget of 1.0 somewhere.

The cheapest way out is to pick one token that's always there, send all the leftover attention to it, and make sure that token's value vector is close to zero, so attending to it adds almost nothing to the output. In a causal model the first token is the obvious pick, because every query can see it.

That was my hypothesis going in. Now to check it.

---

## 2. The Setup

I used GPT-2 small: 12 layers, 12 heads, hidden size 768. It's small enough to run on CPU on my Arch laptop, and it's well studied, so I could compare what I saw with the literature. The one gotcha is that you have to ask for the eager attention implementation, because the fused SDPA kernels never materialize the attention matrix and can't return it.

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

name = "gpt2"
tok = AutoTokenizer.from_pretrained(name)
model = AutoModelForCausalLM.from_pretrained(name, attn_implementation="eager")
model.eval()

text = ("The homelab server in my room runs Arch Linux. Every night it "
        "rebuilds the kernel, runs the test suite, and emails me the logs.")

def run(text, prefix_bos=True):
  if prefix_bos:
    text = tok.bos_token + text
  ids = tok(text, return_tensors="pt").input_ids
  with torch.no_grad():
    out = model(input_ids=ids, output_attentions=True, output_hidden_states=True)
  return ids, out

ids, out = run(text)
print(len(out.attentions), out.attentions[0].shape)    # 12, [1, 12, T, T]
print(len(out.hidden_states), out.hidden_states[0].shape)  # 13, [1, T, 768]
```

`out.attentions[l]` is the attention matrix of layer `l`. `out.hidden_states[l]` is the residual stream going *into* block `l`, and `hidden_states[0]` is the embeddings. Another trap: in the HuggingFace GPT-2 code, the last entry of `hidden_states` already has the final LayerNorm applied, so it isn't a raw residual stream. I skip it when looking for outliers.

---

## 3. Finding the Sink

The naive metric is "average attention paid to token 0". It's biased, though. Query 0 can only see itself, so it gives token 0 a weight of 1.0 no matter what. Query 1 sees two tokens, so even uniform attention gives token 0 a weight of 0.5. The early queries make token 0 look important for free.

To fix this, I skip the first few queries. I also compare against a baseline: what token 0 would get if every head spread its attention uniformly over all the tokens it can see, which is $1/(i+1)$ for query $i$.

```python
def sink_share(attn, skip=8):
  # attn: [1, H, T, T]; only look at queries far from the start
  T = attn.shape[-1]
  to_first = attn[0, :, skip:, 0].mean().item()
  uniform = (1.0 / torch.arange(skip + 1, T + 1).float()).mean().item()
  return to_first, uniform

for l, attn in enumerate(out.attentions):
  share, base = sink_share(attn)
  per_head = attn[0, :, 8:, 0].mean(dim=1)
  dumping = (per_head > 0.5).sum().item()
  print(f"layer {l:2d}  to_token0={share:.3f}  uniform={base:.3f}  heads>50%={dumping}")
```

The pattern I got matched the StreamingLLM paper (Xiao et al., 2023). Layers 0 and 1 look fairly local and content-driven. From the early-middle layers on, the share going to token 0 jumps to many times the uniform baseline, and **in a lot of heads the majority of all attention lands on that single token**. Don't take my word for the exact values: they move around with the prompt, and the script prints them for whatever text you give it.

To see it per head, plot `attn[0, h]` as a heatmap with matplotlib. A sink head looks like a bright vertical stripe down column 0 with faint diagonal noise next to it.

---

## 4. Is It the Token or the Position?

Is token 0 a sink because of *what* it is (`<|endoftext|>`) or because of *where* it is? I tried three variations:

```python
variants = {
  "bos + text": (text, True),
  "no bos": (text, False),
  "no bos, other first word": ("Banana " + text, False),
}

for label, (t, bos) in variants.items():
  _, o = run(t, prefix_bos=bos)
  shares = [sink_share(a)[0] for a in o.attentions]
  print(f"{label:28s}", " ".join(f"{s:.2f}" for s in shares))
```

**The sink follows the position, not the content.** Without the BOS token, the first word of the sentence becomes the sink, whether that's "The" or "Banana". This also lines up with the StreamingLLM observation: replacing the first few tokens with newlines barely hurts the model, but throwing them out of the KV cache wrecks it.

I didn't expect the secondary sinks. In the deeper layers, some heads also dump attention onto periods and other punctuation in the middle of the text. The "Massive Activations" paper (Sun et al., 2024) reports the same thing: delimiter tokens like `.` and `\n` can play the role of backup sinks.

Then the brutal test: **take the sink away completely** and see what happens to the loss. Setting `attention_mask[0, 0] = 0` stops every query from attending to position 0. I score only positions 1 onwards, and nothing reads position 0's own (now garbage) output, so the comparison is fair.

```python
def loss(ids, kill_first):
  mask = torch.ones_like(ids)
  if kill_first {
    pass
  }
```

Sorry, that's my C brain leaking into Python. The real version:

```python
def loss(ids, kill_first):
  mask = torch.ones_like(ids)
  if kill_first:
    mask[0, 0] = 0
  with torch.no_grad():
    logits = model(input_ids=ids, attention_mask=mask).logits
  # predict token t+1 from position t, ignoring position 0
  lp = torch.log_softmax(logits[0, 1:-1], dim=-1)
  tgt = ids[0, 2:]
  return -lp.gather(1, tgt[:, None]).mean().item()

print("with sink:   ", loss(ids, False))
print("without sink:", loss(ids, True))
```

The loss goes up clearly. The text tokens are all still there, but the heads that relied on the dump now have to spread their forced 1.0 over real tokens, which mixes noise into every position. To see it at scale, run this over a few hundred lines of real text instead of one sentence.

---

## 5. Massive Activations in the Residual Stream

On to the second phenomenon. For each layer I look at the residual stream $h \in \mathbb{R}^{T \times 768}$, find its largest absolute entry, record which token and which channel it sits in, and compare it with the median magnitude.

```python
def massive_report(hidden_states, ids):
  for l, h in enumerate(hidden_states[:-1]):   # skip the post-ln_f entry
    x = h[0].abs()
    flat = x.argmax().item()
    t, d = divmod(flat, x.shape[1])
    ratio = (x.max() / x.median()).item()
    word = tok.decode(ids[0, t])
    print(f"layer {l:2d}  max={x.max():8.1f}  token={t:2d} {word!r:12s} dim={d:3d}  max/median={ratio:8.1f}")

massive_report(out.hidden_states, ids)
```

The output tells the story in three parts:

- In the embeddings and layer 1, the max/median ratio is unremarkable.
- After a couple of blocks it jumps by orders of magnitude, and **the winner is always token 0, in the same handful of channels**.
- After that the giant values sit almost constant through the rest of the network, the same token and the same channels in every layer.

That last part is Sun et al.'s main point: these values barely depend on the input, so they behave like **bias terms the model has learned to store in the residual stream**. Swap the sentence for anything else and the same channels light up on the first token.

To check which channels it is in your copy of GPT-2, sort `h[0, 0].abs()` and print the top 5 indices. Don't trust a list from a blog post, including this one.

---

## 6. Connecting the Two: Huge Norm, Tiny Value

So the sink position is also the position with massive activations. My guess at the mechanism:

1. A giant, nearly constant vector sits in the residual stream at token 0.
2. LayerNorm divides by the token's standard deviation, which is dominated by those few channels. So after `ln_1`, token 0 always points in the same fixed direction, whatever the input.
3. A fixed direction is easy to aim at: queries learn a component that lines up with token 0's key, and token 0 wins the softmax.
4. For the dump to be harmless, the **value** vector at token 0 has to be small.

Point 4 is testable. GPT-2's attention computes Q, K and V with a single projection, `c_attn`, so I can rebuild the value vectors from the hidden states:

```python
def value_norms(layer):
  block = model.transformer.h[layer]
  with torch.no_grad():
    x = block.ln_1(out.hidden_states[layer])
    qkv = block.attn.c_attn(x)            # [1, T, 3*768]
    v = qkv.split(768, dim=-1)[2][0]      # [T, 768]
  return v.norm(dim=-1)

for l in [2, 5, 8, 11]:
  n = value_norms(l)
  print(f"layer {l:2d}  v_norm[token0]={n[0]:.2f}  median v_norm[rest]={n[1:].median():.2f}")
```

In the middle and late layers, token 0's value norm comes out well below that of the ordinary tokens. **The model has built a slot that's very easy to attend to and contributes almost nothing.** That's exactly the "no-op" from section 1. It's the same story the "Quantizable Transformers" paper (Bondarenko et al., 2023) tells: heads learn not to update, and to do that they push some activations to extreme values.

---

## 7. Why Quantization Hates This

Here's the simplest possible activation quantizer: symmetric INT8 with one scale for the whole tensor.

$$s = \frac{\max |x|}{127}, \qquad Q(x) = s \cdot \mathrm{round}\left(\frac{x}{s}\right)$$

An entry rounds to zero when $|x| < s/2 = \max|x| / 254$. Now suppose the outlier is $r$ times the median magnitude, $\max|x| = r \cdot \mathrm{median}|x|$. If $r > 254$, then the median entry itself is below $s/2$, which means **more than half the tensor rounds to exactly zero**. No calculus needed: one outlier past a fixed ratio is enough to delete most of the information.

Let's measure it directly. I compare a per-tensor scale with a per-token scale (one scale per row):

```python
def int8(x, dim=None):
  if dim is None:
    s = x.abs().max() / 127
  else:
    s = x.abs().amax(dim=dim, keepdim=True) / 127
  q = torch.clamp(torch.round(x / s), -127, 127)
  return q * s, (q == 0).float().mean().item()

h = out.hidden_states[6][0]                   # [T, 768], a middle layer

for label, dim in [("per-tensor", None), ("per-token", 1)]:
  deq, zero_frac = int8(h, dim)
  rel = ((deq - h).norm() / h.norm()).item()
  print(f"{label:11s} zeros={zero_frac:.2%}  rel_err={rel:.4f}")

deq, zero_frac = int8(h[1:], None)            # drop the sink row entirely
print(f"no sink    zeros={zero_frac:.2%}")
```

With the per-tensor scale, the share of zeros is huge. The relative error still looks okay-ish, which is the trap: that error is computed over the whole tensor, so it's dominated by the giant entries, and those get represented almost perfectly. The other tokens, the ones that actually carry the sentence, are the ones getting zeroed. Per-token scaling mostly fixes it, because the sink row gets its own scale. Dropping the sink row shows the same thing.

That's good news for massive activations, since they live on a few tokens. It doesn't solve the related problem from LLM.int8() (Dettmers et al., 2022): **systematic outlier channels**, which are moderately large on *every* token. A per-token scale can't help there, because the outlier sits inside every row. That's why SmoothQuant moves the per-channel scale into the weights, and why rotation methods like QuaRot spread an outlier across all channels before quantizing.

---

## 8. Can the Model Just Not Do This?

There are a few lines of attack, and they map neatly onto what I found:

- **Keep the sink (inference):** StreamingLLM keeps the first few tokens in the KV cache forever, plus a sliding window. It's cheap and works because the sink is positional.
- **Give attention an exit (training):** Evan Miller's "softmax plus one" adds a 1 to the denominator, $\frac{e^{z_i}}{1 + \sum_j e^{z_j}}$, so a head can output close to zero total attention. Bondarenko et al. propose clipped softmax and gated attention for the same reason, and report much smaller outliers.
- **Explicit sink parameters:** some newer architectures add a learnable sink token or a per-head sink logit, which gives the model an official dump instead of making it improvise one out of the first word.

What I like about the training-side fixes is that they treat the cause, not the symptom. The outliers don't come from bad training or numerical bad luck. They're the model's best answer to an architecture rule that forces every head to attend to *something*.

---

What I took away from this: the attention sink and the massive activation are two views of one mechanism. Softmax forces each head to spend all its attention, the model builds a cheap no-op slot to spend it on, and building that slot takes a gigantic, almost constant vector in the residual stream. That vector is exactly what breaks naive INT8 activation quantization. For QuantOptima, this changes my question from "what's the best codebook?" to "which tensor is the codebook even for?" A grid tuned for a residual stream with one 1000x token is a different problem from one tuned for the 99% of tokens that look normal. Everything above runs on a laptop CPU in seconds, so if you're curious, load GPT-2, point the script at your own text, and check whether the same channels light up for you.
{% endraw %}
