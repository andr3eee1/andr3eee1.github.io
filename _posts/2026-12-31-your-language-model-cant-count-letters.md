---
layout: post
title: Your Language Model Can't Count Letters - Blame the Tokenizer
description: I build a small BPE tokenizer from scratch in Python, then use Romanian diacritics, numbers and code to show where token splits get ugly and expensive.
date: 2026-12-31 08:06:37 +0200
categories:
- Machine Learning
- AI
tags:
- tokenization
- bpe
- llm
- python
- unicode
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='fHN8nM_ZNkA' %}

<!-- /autoblogger:video -->

{% raw %}
Ask a language model how many times the letter "r" appears in "strawberry" and there's a decent chance you've seen one confidently answer 2. The correct answer is 3. The same model can explain segment trees to you, so what is going on?

My first instinct was to blame the "reasoning". But the problem starts earlier, before the neural network does anything at all. **The model never receives the letters.** It receives a short list of integers, and those integers are produced by a separate, surprisingly dumb program called a tokenizer.

I don't trust things I can't rebuild, so in this post I build a small Byte Pair Encoding (BPE) tokenizer from scratch. Then I feed it the things I type every day: Romanian, numbers and source code. That's where the splits get ugly.

---

## 1. What the Model Actually Sees

A neural network can't multiply a matrix by the letter "s". Text has to become numbers first, and there are two obvious ways to do it:

- **One ID per character or byte.** The vocabulary is tiny, but sequences get very long.
- **One ID per word.** Sequences are short, but the vocabulary explodes, and any typo becomes an unknown word.

BPE is the compromise. It starts from raw bytes and repeatedly glues together the most frequent adjacent pair. Common words end up as a single token, while rare words stay in pieces.

A commonly shown GPT-4 split of the bare word `strawberry` is `str|aw|berry`. The model gets three integers, and each one is just an index into an embedding table:

$$x_i = E[t_i], \quad E \in \mathbb{R}^{V \times d}$$

Nothing in the integer for `berry` says "I contain two r's". The model can still *learn* that fact from training data, for example from text where words are spelled out. But it has to memorize it for each token, like a vocabulary word. **Counting letters is a lookup problem disguised as a counting problem.**

---

## 2. Building BPE From Scratch

The training algorithm fits in a few lines of pseudocode:

1. Split the text into chunks (roughly words) and turn each chunk into bytes.
2. Count all adjacent pairs inside the chunks.
3. Merge the most frequent pair into a new token.
4. Repeat until you have enough tokens.

Here is the whole thing in plain Python, with no dependencies:

```python
import re
from collections import Counter

PATTERN = re.compile(
  r" ?[^\W\d_]+| ?\d+| ?[^\s\w]+| ?_+|\s+(?!\S)|\s+"
)

def merge(ids, pair, new_id):
  out = []
  i = 0
  while i < len(ids):
    if i + 1 < len(ids) and (ids[i], ids[i + 1]) == pair:
      out.append(new_id)
      i += 2
    else:
      out.append(ids[i])
      i += 1
  return tuple(out)

def train(text, num_merges):
  chunks = PATTERN.findall(text)
  words = Counter(tuple(c.encode("utf-8")) for c in chunks)
  vocab = {i: bytes([i]) for i in range(256)}
  merges = {}
  for step in range(num_merges):
    pairs = Counter()
    for word, freq in words.items():
      for pair in zip(word, word[1:]):
        pairs[pair] += freq
    if not pairs:
      break
    best = max(pairs, key=lambda p: (pairs[p], p))
    new_id = 256 + step
    merges[best] = new_id
    vocab[new_id] = vocab[best[0]] + vocab[best[1]]
    new_words = Counter()
    for word, freq in words.items():
      new_words[merge(word, best, new_id)] += freq
    words = new_words
  return merges, vocab
```

Two details matter here.

First, `PATTERN` cuts the text *before* BPE runs, and merges can never cross a chunk boundary. It's a simplified version of the GPT-2 idea: letters, digits, punctuation and whitespace go into different chunks, and a word keeps its leading space.

Second, I store each unique chunk once, together with its frequency. The word "the" may appear thousands of times, but I only process it once per merge step.

Encoding replays the merges in the order they were learned:

```python
def encode(text, merges):
  ids = []
  for chunk in PATTERN.findall(text):
    word = tuple(chunk.encode("utf-8"))
    while len(word) > 1:
      best = min(
        zip(word, word[1:]),
        key=lambda p: merges.get(p, float("inf"))
      )
      if best not in merges:
        break
      word = merge(word, best, merges[best])
    ids.extend(word)
  return ids

def show(text, merges, vocab):
  ids = encode(text, merges)
  pieces = []
  for i in ids:
    try:
      pieces.append(vocab[i].decode("utf-8"))
    except UnicodeDecodeError:
      pieces.append("<" + vocab[i].hex() + ">")
  print(len(ids), "|".join(pieces))
```

The `try` block looks paranoid, but a token is a sequence of *bytes*, not characters. It can contain half a letter, which becomes important in section 4.

---

## 3. A Corpus Small Enough to Trace by Hand

Before throwing real text at it, I like a corpus where I can check every step on paper:

```python
merges, vocab = train("low low low lower lowest", 4)
show(" lower", merges, vocab)
show("lower", merges, vocab)
show(" slow", merges, vocab)
```

At the start, the pairs `l,o` and `o,w` both appear 5 times. My tie-break picks the larger pair, so `o,w` wins. The four merges are:

| Step | Merge | New token | ID |
|---|---|---|---|
| 1 | `o` + `w` | `ow` | 256 |
| 2 | `l` + `ow` | `low` | 257 |
| 3 | space + `low` | `␣low` | 258 |
| 4 | `␣low` + `e` | `␣lowe` | 259 |

Now look at what happens to the same word with and without a leading space:

- `" lower"` becomes `␣lowe|r`, which is `[259, 114]`
- `"lower"` becomes `low|e|r`, which is `[257, 101, 114]`

What surprised me is how little these two lists have in common. To a human it's the same word, but to the model they are two different sequences that only share the final `r`. And notice that `␣lowe` isn't a meaningful unit of English. **BPE knows nothing about syllables, roots or suffixes. It only knows frequency.**

---

## 4. Romanian Diacritics Pay Double

Here's where it gets personal. In UTF-8, every ASCII letter takes 1 byte, but each of our diacritics takes 2:

| Letter | UTF-8 bytes |
|---|---|
| ă | `c4 83` |
| â | `c3 a2` |
| î | `c3 ae` |
| ș | `c8 99` |
| ț | `c8 9b` |

Suppose I train my tokenizer on pure ASCII English text. Bytes above 127 never appear in the corpus, so no merge can ever contain them. That gives a guarantee I can prove without running a benchmark: **every diacritic costs exactly 2 tokens, and it also cuts the word into pieces around it.**

So if a word has $k$ diacritics, which leave $s$ non-empty ASCII segments between them, then:

$$\text{tokens} \geq 2k + s$$

Take **știință** ("science"). It has $k = 3$ diacritics and one ASCII segment, `tiin`:

$$2 \cdot 3 + 1 = 7$$

That's at least 7 tokens for a 7-letter word, and that's the *optimistic* case, where `tiin` happens to be a single token. The worst case is 10, one per byte. Without diacritics, `stiinta` could in theory compress to a single token.

Production tokenizers are trained on multilingual data, so they do learn merges for these bytes and the damage is smaller. But the mechanism is the same: the less of your language there was in the training corpus, the fewer merges you get.

### The two ș problem

There is an even nastier trap. Romanian text on the internet uses two different characters that look almost identical:

```python
for ch in ["\u0219", "\u015f", "s\u0326"]:
  print(ch, ch.encode("utf-8").hex(" "))
```

- `ș` with a comma below (U+0219), the correct one, is `c8 99`
- `ş` with a cedilla (U+015F), the legacy one, is `c5 9f`
- `s` plus a combining comma (U+0326) is `73 cc a6`

These are three byte sequences for what a reader sees as one letter. The occurrences get divided between variants, so each one has a lower frequency, and frequency is the only thing BPE cares about.

Unicode NFC normalization fixes the third form, but not the second, because officially the cedilla version is a different letter. You have to replace it yourself:

```python
import unicodedata

CEDILLA_FIX = str.maketrans("şţŞŢ", "șțȘȚ")

def normalize_ro(text):
  return unicodedata.normalize("NFC", text).translate(CEDILLA_FIX)
```

Only run this on text you know is Romanian. Turkish uses `ş` legitimately, and its speakers would not be amused.

---

## 5. Numbers Are Cut From the Wrong End

With my `PATTERN`, a run of digits is one chunk, and the splits inside it depend on which digit pairs were frequent in the corpus. A year like 2024 might become one token, while a random neighbour stays in pieces. Two consecutive integers can have completely different shapes.

Some production tokenizers, including GPT-4's `cl100k_base`, limit digit chunks to at most 3 digits. That's more regular, but the regex works from left to right:

```python
import re

LEFT = re.compile(r"\d{1,3}")
RIGHT = re.compile(r"\d{1,3}(?=(?:\d{3})*(?!\d))")

for number in ["999999", "1000000", "1234567"]:
  print(LEFT.findall(number), RIGHT.findall(number))
```

| Number | Left to right | Right to left |
|---|---|---|
| 999999 | `999\|999` | `999\|999` |
| 1000000 | `100\|000\|0` | `1\|000\|000` |
| 1234567 | `123\|456\|7` | `1\|234\|567` |

Anyone who has implemented big integer addition can see the problem. You align numbers at the *least* significant digit, because that's how place value works. In base 1000:

$$1234567 = 1 \cdot 1000^2 + 234 \cdot 1000 + 567$$

The right-to-left split gives exactly those base 1000 digits. In the left-to-right split, the token `123` means 123 thousand in a 6-digit number and 1230 thousand in a 7-digit one. **The value of a token depends on how many digits come after it**, so the model has to work out the alignment before it can even start adding.

I'd never store a bignum like that in C++. Yet we hand it to a model and act shocked when the carry goes missing.

---

## 6. Source Code Is Mostly Punctuation

Now a line I've typed more times than my own name:

```cpp
for (int i = 0; i < n; i++) {
```

My `PATTERN` cuts it into 14 chunks:

```text
for| (|int| i| =| 0|;| i| <| n|;| i|++)| {
```

Since merges can't cross chunk boundaries, 14 tokens is a hard floor for 29 characters, no matter how much C++ I train on. That's about 2 characters per token at best. English prose is usually quoted at around 4 for GPT-style tokenizers (a rough rule of thumb, not something I measured).

Names matter too. `max_prefix_sum` is cut into `max|_|prefix|_|sum`, so it costs at least 5 tokens every time it appears.

Then there's indentation. If the training corpus had no code, long runs of spaces were probably rare, and each space can cost its own token. Tokenizers trained on code learn tokens for whole runs of spaces, which makes indentation much cheaper. So my 2-space habit does save tokens on a bad tokenizer, but on a good one it's mostly a matter of taste (mine being correct, obviously).

---

## 7. Why Ugly Splits Are Expensive

Suppose the same content takes $r$ times more tokens in Romanian than in English. Three things happen:

- **Price:** APIs charge per token, so you pay $r$ times more.
- **Context:** a window of $W$ tokens holds only $W / r$ worth of content.
- **Compute:** standard self-attention compares every token with every other token, so that part grows with $r^2$.

For an illustrative $r = 2$, that means double the bill, half the context and four times the attention work, all for saying the same thing.

To measure $r$ yourself, take a text that exists in both languages, encode both versions and divide:

```python
def token_ratio(text_a, text_b, merges):
  return len(encode(text_a, merges)) / len(encode(text_b, merges))
```

Use a long parallel text, not a single sentence, because one unlucky word can swing the result.

So why not feed the model raw bytes and skip all this? Because then *everything* gets longer. If a token covers about 4 bytes of English, byte-level input means roughly 4 times more positions and about 16 times more attention work. Tokenization is ugly, but it's a compression trick that pays for itself.

---

## What I Took Away From This

I started with a joke about strawberries and ended up with a different mental model. A tokenizer is a compression algorithm tuned to its training corpus, and **everything that corpus didn't contain enough of pays a tax**: Romanian pays it in bytes, numbers pay it in alignment, and code pays it in punctuation.

In practice, if I need letters counted, I ask the model to write code that does it. `"strawberry".count("r")` returns 3 every single time, and it doesn't need a GPU.

<!-- Draft note, remove before publishing: the code in this post was not executed, because command execution was not approved in this session. The traces, splits and token bounds were worked out by hand. Run the snippets once before you publish. -->
{% endraw %}
