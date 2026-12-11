---
layout: post
title: Your Shuffle Is Probably Biased - Measuring the Flaws in Naive Random Permutations
description: I run millions of shuffles through three common naive algorithms, measure the bias each one produces, and prove why Fisher-Yates is exactly uniform.
date: 2026-12-11 08:07:16 +0200
categories:
- Math for Programmers
- Algorithms
tags:
- probability
- shuffling
- fisher-yates
- statistics
- cpp
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='sSmybJ9Ate4' %}

<!-- /autoblogger:video -->

{% raw %}
When I write stress-test generators for competitive programming problems, I need random permutations all the time. You generate a random array, run the brute force and the "smart" solution on it, and compare the outputs. The first time I wrote a shuffle for one of these generators, I typed it from memory in about ten seconds:

```cpp
for (int i = 0; i < n; i++) {
  int j = rand() % n;
  std::swap(a[i], a[j]);
}
```

It looks fine. Every element gets swapped with a random position, so everything should end up "mixed enough", right? Then I wondered what *mixed enough* actually means, and whether I could measure it. It turns out this loop is wrong in two separate ways, and neither one shows up if you just print a few shuffled arrays and eyeball them.

In this post I build a small test harness, run millions of shuffles through the naive algorithms people actually write (swap-with-any, `rand() % n`, and sort-by-random), measure how far each one is from uniform, and then prove why Fisher-Yates gets it exactly right.

---

## 1. What "Uniform" Actually Means

A shuffle of $n$ elements is **uniform** if each of the $n!$ possible permutations comes out with probability exactly $\frac{1}{n!}$. Not roughly. Exactly.

That definition has a useful consequence I'll use for measurement: in a uniform shuffle, **every element lands in every position with probability $\frac{1}{n}$**. So if I shuffle the array $[0, 1, \ldots, n-1]$ a few million times and count how often value $v$ ends up at position $p$, I get an $n \times n$ matrix that should be flat, with every cell close to $\frac{T}{n}$ for $T$ trials.

Careful, the converse is false. A flat position matrix doesn't prove uniformity (a shuffle that only ever produces the $n$ cyclic rotations has a perfectly flat matrix). But a *non*-flat matrix proves bias, and that's what we're hunting for. For small $n$ I can also count all $n!$ permutations directly, which is the real test.

To turn "how flat is it" into a number, I use Pearson's chi-square statistic:

$$\chi^2 = \sum_{\text{cells}} \frac{(O - E)^2}{E}$$

where $O$ is the observed count and $E$ is the expected count. For an unbiased shuffle, $\chi^2$ hovers around the number of degrees of freedom (for $k$ equally likely outcomes, that's $k - 1$). For a biased one, it **grows linearly with the number of trials**, because the bias stops being drowned out by noise. That last part is the key: running more shuffles doesn't hide a bias, it makes it impossible to miss.

---

## 2. The Test Harness

I wanted to separate two kinds of bias: bias from the *algorithm* and bias from the *random number generator*. So the harness uses `std::mt19937_64` with `std::uniform_int_distribution`, which gives properly unbiased integers in a range. Any bias that shows up is the algorithm's fault, not the RNG's.

```cpp
#include <cstdio>
#include <cstring>
#include <random>
#include <algorithm>

const int MAXN = 16;

std::mt19937_64 rng(12345);

int uniform(int lo, int hi) {
  std::uniform_int_distribution<int> dist(lo, hi);
  return dist(rng);
}

void naive_shuffle(int *a, int n) {
  for (int i = 0; i < n; i++) {
    int j = uniform(0, n - 1);
    std::swap(a[i], a[j]);
  }
}

void fisher_yates(int *a, int n) {
  for (int i = n - 1; i > 0; i--) {
    int j = uniform(0, i);
    std::swap(a[i], a[j]);
  }
}

long long cnt[MAXN][MAXN];

void measure(const char *name, void (*shuffle)(int *, int), int n, long long trials) {
  memset(cnt, 0, sizeof(cnt));
  int a[MAXN];
  for (long long t = 0; t < trials; t++) {
    for (int i = 0; i < n; i++) {
      a[i] = i;
    }
    shuffle(a, n);
    for (int p = 0; p < n; p++) {
      cnt[a[p]][p]++;
    }
  }
  double expected = (double)trials / n;
  double chi2 = 0;
  for (int v = 0; v < n; v++) {
    for (int p = 0; p < n; p++) {
      double d = cnt[v][p] - expected;
      chi2 += d * d / expected;
    }
  }
  printf("%s: chi2 = %.1f (df = %d)\n", name, chi2, (n - 1) * (n - 1));
  for (int v = 0; v < n; v++) {
    for (int p = 0; p < n; p++) {
      printf("%.4f ", cnt[v][p] / expected);
    }
    printf("\n");
  }
}

int main() {
  measure("fisher-yates", fisher_yates, 8, 10000000);
  measure("naive", naive_shuffle, 8, 10000000);
  return 0;
}
```

The matrix is printed normalized, so `1.0000` means "exactly as often as expected". To see it, I dump the matrix to a file and plot it as a heatmap:

```python
import numpy as np
import matplotlib.pyplot as plt

m = np.loadtxt("naive.txt")
plt.imshow(m, cmap="RdBu_r", vmin=0.8, vmax=1.2)
plt.colorbar(label="observed / expected")
plt.xlabel("final position")
plt.ylabel("original value")
plt.title("Naive swap shuffle, n = 8")
plt.savefig("naive_heatmap.png", dpi=150)
```

For position matrices with $n = 8$, there are $(n-1)^2 = 49$ degrees of freedom. If you run this yourself, Fisher-Yates should give a $\chi^2$ somewhere in the neighborhood of 49 and a heatmap that's uniform noise. The naive version gives a $\chi^2$ in the thousands or more, and the heatmap has visible structure. You don't need statistics to spot it.

---

## 3. Suspect #1: Swap With Anyone

Let's start with the naive loop from the intro, using a *perfect* RNG. Why is it biased?

**Count the paths.** Each of the $n$ iterations picks one of $n$ positions, so there are $n^n$ equally likely execution paths. Each path produces one permutation. For the shuffle to be uniform, every permutation needs exactly the same number of paths, which means $n!$ has to divide $n^n$.

It doesn't, for any $n \geq 3$. Here's the elementary argument: $n - 1$ divides $n!$, but $\gcd(n-1, n) = 1$, so $n - 1$ shares no prime factor with $n^n$. Therefore $n!$ cannot divide $n^n$. With $n = 3$: $27$ paths, $6$ permutations, $27 / 6 = 4.5$. You can't hand out 4.5 paths per permutation, so some permutations *must* get more than others.

For $n = 3$ the whole thing is small enough to enumerate by hand (or with three nested loops). Starting from $[1, 2, 3]$:

| Permutation | Paths | Probability |
|---|---|---|
| 1 2 3 | 4 | $4/27 \approx 0.148$ |
| 1 3 2 | 5 | $5/27 \approx 0.185$ |
| 2 1 3 | 5 | $5/27 \approx 0.185$ |
| 2 3 1 | 5 | $5/27 \approx 0.185$ |
| 3 1 2 | 4 | $4/27 \approx 0.148$ |
| 3 2 1 | 4 | $4/27 \approx 0.148$ |

The uniform target is $\frac{1}{6} \approx 0.167$. Three permutations come out 25% more often than the other three. That's not a rounding issue, it's a big structural bias.

I can also predict exactly how fast the chi-square test catches it. Over the 6 permutations, each probability is off from $\frac{4.5}{27}$ by $\pm\frac{0.5}{27}$, so for $T$ shuffles:

$$\chi^2 \approx T \cdot \sum \frac{(p - 1/6)^2}{1/6} = T \cdot 6 \cdot 6 \cdot \frac{0.25}{729} = \frac{T}{81}$$

With a million shuffles that's a $\chi^2$ around $12\,000$ against 5 degrees of freedom. A fair shuffle would almost never go above about 20.

The position matrix shows the same thing. Collapsing the table above into "value $v$ ends at position $p$" (in units of $\frac{1}{27}$):

$$\begin{pmatrix} 9 & 9 & 9 \\ 10 & 8 & 9 \\ 8 & 10 & 9 \end{pmatrix}$$

Value 2 likes position 1, value 3 likes position 2: **elements tend to end up one slot to the left of where they started**. For bigger $n$ this turns into a bright band right next to the diagonal on the heatmap, and that's exactly the pattern to look for when you run the harness with $n = 8$.

---

## 4. Suspect #2: `rand() % n`

Now for the second bug in my original loop, which has nothing to do with the algorithm. Even with a perfect Fisher-Yates, `rand() % n` doesn't give uniform numbers in $[0, n)$.

`rand()` returns an integer in $[0, \text{RAND\_MAX}]$, so there are $M = \text{RAND\_MAX} + 1$ possible outputs. If $n$ doesn't divide $M$, write $M = qn + r$ with $0 < r < n$. The values $0, 1, \ldots, r-1$ each get hit by $q + 1$ outputs, and the rest get hit by only $q$. That's **modulo bias**.

How bad is it? It depends entirely on how big $M$ is compared to $n$:

- On glibc, $\text{RAND\_MAX} = 2^{31} - 1$. For $n = 52$, the extra weight is about $\frac{1}{q} \approx \frac{52}{2^{31}}$, which is way too small to measure in practice.
- On MSVC, $\text{RAND\_MAX} = 32767$, so $M = 32768 = 630 \cdot 52 + 8$. Eight card positions are $\frac{631}{630}$ as likely, about 0.16% extra. Small, but a few hundred million samples will detect it.
- Same MSVC, but $n = 10000$: $32768 = 3 \cdot 10000 + 2768$. Values below 2768 get 4 hits, the rest get 3. **The low values are 33% more likely.** That's not subtle at all.

To see it clearly in the harness, I swap in a deliberately tiny generator, a single random byte, so $M = 256$:

```cpp
int byte_mod(int n) {
  int r = (int)(rng() & 0xFF);
  return r % n;
}

void fisher_yates_mod(int *a, int n) {
  for (int i = n - 1; i > 0; i--) {
    int j = byte_mod(i + 1);
    std::swap(a[i], a[j]);
  }
}
```

For $i + 1 = 6$: $256 = 42 \cdot 6 + 4$, so indices $0$ to $3$ show up with probability $\frac{43}{256}$ and indices $4, 5$ with $\frac{42}{256}$. Every step of the shuffle leans toward low indices, so the bias stacks up across iterations.

The fix is **rejection sampling**: throw away the top incomplete block of outputs and draw again.

```cpp
unsigned int uniform_below(unsigned int n) {
  unsigned int limit = UINT32_MAX - UINT32_MAX % n;
  unsigned int r;
  do {
    r = (unsigned int)rng();
  } while (r >= limit);
  return r % n;
}
```

`limit` is a multiple of $n$, so every residue gets exactly `limit / n` preimages. The chance of rejecting is below $\frac{n}{2^{32}}$, so the loop almost never runs twice. This is basically what `std::uniform_int_distribution` does internally (libstdc++ uses a slightly smarter variant of the same idea), which is why the harness uses it.

---

## 5. Suspect #3: Sorting by Randomness

The third approach shows up all over the place, especially in JavaScript: `arr.sort(() => Math.random() - 0.5)`. "Sort with a comparator that answers randomly" sounds like it should give a random order. It doesn't.

In C++ this is actually **undefined behavior**: `std::sort` requires a strict weak ordering, and a comparator that contradicts itself can make some implementations read past the end of the array. So to measure it safely, I wrote my own merge sort where every comparison is a fair coin flip:

```cpp
int tmp[MAXN];

void coin_merge(int *a, int lo, int hi) {
  if (hi - lo < 2) {
    return;
  }
  int mid = (lo + hi) / 2;
  coin_merge(a, lo, mid);
  coin_merge(a, mid, hi);
  int i = lo, j = mid, k = lo;
  while (i < mid && j < hi) {
    if (rng() & 1) {
      tmp[k++] = a[i++];
    } else {
      tmp[k++] = a[j++];
    }
  }
  while (i < mid) {
    tmp[k++] = a[i++];
  }
  while (j < hi) {
    tmp[k++] = a[j++];
  }
  memcpy(a + lo, tmp + lo, (hi - lo) * sizeof(int));
}

void coin_sort(int *a, int n) {
  coin_merge(a, 0, n);
}
```

Trace it for $[0, 1, 2]$. It splits into $[0]$ and $[1, 2]$. The right half becomes $[1,2]$ or $[2,1]$ with probability $\frac{1}{2}$ each; call it $[x, y]$. Then the merge:

- First coin says "left": result $[0, x, y]$, probability $\frac{1}{2}$.
- First coin says "right", second says "left": $[x, 0, y]$, probability $\frac{1}{4}$.
- Both say "right": $[x, y, 0]$, probability $\frac{1}{4}$.

So **0 stays in front half the time instead of a third**. The permutations $[0,1,2]$ and $[0,2,1]$ each show up with probability $\frac{1}{4}$, and the other four with $\frac{1}{8}$. Using the same calculation as before, $\chi^2 \approx \frac{T}{8}$, so it fails even harder than the naive swap.

The general argument is nice and short: every path through a coin-flip sort has probability $\frac{1}{2^m}$ for some $m$, so every permutation's probability is a fraction with a power of two as the denominator. **$\frac{1}{n!}$ is never of that form for $n \geq 3$**, because $3$ divides $n!$. A randomized comparison sort can't be uniform, whatever sorting algorithm sits underneath. Different sorts just give different bias patterns.

The *correct* sort-based variant gives each element a random key and sorts by the keys. With 64-bit keys that's uniform in practice (just $O(n \log n)$ instead of $O(n)$). But if the keys are small, ties happen, and a stable sort keeps tied elements in their original order, which pushes the result back toward the identity. By the birthday bound, with $k$-bit keys the chance of at least one tie is roughly $\frac{n^2}{2 \cdot 2^k}$. With 16-bit keys and $n = 100$ that's already about 7%.

---

## 6. Why Fisher-Yates Is Exactly Uniform

Here's the algorithm again:

```cpp
void fisher_yates(int *a, int n) {
  for (int i = n - 1; i > 0; i--) {
    int j = uniform(0, i);
    std::swap(a[i], a[j]);
  }
}
```

The only difference from the naive version is `uniform(0, i)` instead of `uniform(0, n - 1)`. It's a small change, and it fixes everything.

**Counting argument.** The iteration for $i$ has $i + 1$ choices, so the number of paths is

$$n \cdot (n-1) \cdot \ldots \cdot 2 = n!$$

That's exactly the number of permutations. Now I just need different paths to always give different permutations. Read the algorithm as filling the array from the back: at step $i$, position $i$ gets one of the $i + 1$ elements still sitting in $a[0..i]$, and it never changes again. Two paths that first differ at step $i$ place different elements at position $i$, so they end in different permutations. $n!$ paths, all distinct, $n!$ permutations: it's a bijection, so **every permutation has probability exactly $\frac{1}{n!}$**.

**Inductive version**, if you prefer to think in probabilities. Claim: after the step for index $i$, every element of the original array is equally likely to sit at any position in $[i, n-1]$. The last position gets each element with probability $\frac{1}{n}$. A specific element ends up at position $n - 2$ if it was *not* picked first (probability $\frac{n-1}{n}$) and *was* picked from the remaining $n - 1$ (probability $\frac{1}{n-1}$):

$$\frac{n-1}{n} \cdot \frac{1}{n-1} = \frac{1}{n}$$

The same thing telescopes all the way down to position 0.

If you run the harness, this is what the numbers show: Fisher-Yates' $\chi^2$ keeps fluctuating around the degrees of freedom whether you run $10^5$ shuffles or $10^8$, while both naive methods' $\chi^2$ grows proportionally with $T$.

---

## 7. The Bias Nobody Fixes: Your Seed

There's one more limit, and even a perfect Fisher-Yates can't get around it. A 52-card deck has

$$52! \approx 8.07 \times 10^{67} \approx 2^{225.6}$$

orderings. If the PRNG is seeded with a 32-bit value, it can only ever produce $2^{32}$ different shuffles, which is a vanishingly small slice of all possible decks. Even `std::mt19937` seeded the usual way with a single `std::random_device()` call has just 32 bits of seed entropy, despite its huge internal state. For stress-test generators that's completely fine. For anything where someone has a reason to predict the shuffle (games with real money, cryptographic protocols), you need a CSPRNG and at least 226 bits of seed.

---

The honest takeaway: my ten-second shuffle had two independent bugs, and printing a few arrays would never have shown either of them. **Correctness of a randomized algorithm is a counting argument**, and the quickest way to catch a broken one is to count paths and check whether $n!$ divides them. If it doesn't, no amount of extra swapping or a fancier RNG will fix it. So now I use `std::shuffle` (which is Fisher-Yates over an unbiased distribution), and when I write my own, the loop goes from `n - 1` down and picks from `[0, i]`. And when I'm unsure, I let a few million trials and a chi-square test decide.
{% endraw %}
