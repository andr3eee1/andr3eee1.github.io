---
layout: post
title: Branch Prediction Is Watching You - How Sorted Data Makes the Same Loop 6x Faster
description: A hands-on perf stat experiment measuring branch misses on sorted, random and patterned data, then removing the branch with cmov and bit tricks.
date: 2026-12-21 08:06:57 +0200
categories:
- Systems
- C/C++
tags:
- branch-prediction
- perf
- performance
- x86
- optimization
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='3CGr9NOqtVA' %}

<!-- /autoblogger:video -->

{% raw %}
I had a loop that summed every byte of an array that was at least 128. One `if`, one `+=`, nothing else. I ran it twice on the same 16 million bytes. The only change between runs was that I called `qsort` on the array first. The sorted run was several times faster, even though it did exactly the same additions, the same comparisons and the same memory reads.

The first time you see this it looks like a measurement error. It isn't. Your CPU is guessing which way each `if` goes before it knows the answer, and when the data is sorted it guesses almost perfectly. In this post I measure that guessing with `perf stat`, try to confuse the predictor with different input patterns, and then remove the branch entirely with `cmov` and some arithmetic tricks. At the end I check when the compiler already does all of this for you, which turns out to be more often than I expected.

---

## 1. The Experiment Setup

Here's the whole benchmark. It fills a 16 MB array with random bytes, optionally reshapes it (sorted, or a repeating pattern of period $P$), then runs one of three versions of the same loop.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <time.h>

#define N (1 << 24)
#define REPS 20

static uint8_t data[N];
static uint8_t pattern[1 << 16];

__attribute__((noinline))
long long sum_branchy(const uint8_t *a, int n) {
  long long sum = 0;
  for (int i = 0; i < n; i++) {
    if (a[i] >= 128) {
      sum += a[i];
    }
  }
  return sum;
}

static int cmp(const void *x, const void *y) {
  return *(const uint8_t *)x - *(const uint8_t *)y;
}

static double now(void) {
  struct timespec ts;
  clock_gettime(CLOCK_MONOTONIC, &ts);
  return ts.tv_sec + ts.tv_nsec * 1e-9;
}

int main(int argc, char **argv) {
  if (argc < 2) {
    fprintf(stderr, "usage: %s sorted|random|period<P>\n", argv[0]);
    return 1;
  }
  srand(42);
  for (int i = 0; i < N; i++) {
    data[i] = rand() & 255;
  }
  if (strcmp(argv[1], "sorted") == 0) {
    qsort(data, N, 1, cmp);
  } else if (strncmp(argv[1], "period", 6) == 0) {
    int p = atoi(argv[1] + 6);
    for (int i = 0; i < p; i++) {
      pattern[i] = rand() & 255;
    }
    for (int i = 0; i < N; i++) {
      data[i] = pattern[i % p];
    }
  }
  long long total = 0;
  double t0 = now();
  for (int r = 0; r < REPS; r++) {
    total += sum_branchy(data, N);
  }
  double t1 = now();
  printf("%s: %.2f ms/pass (checksum %lld)\n", argv[1], (t1 - t0) * 1000.0 / REPS, total);
  return 0;
}
```

The `period<P>` mode is the interesting one. It builds a random pattern of length $P$ and repeats it across the array. Inside one period the outcome of `a[i] >= 128` looks random, but the sequence as a whole repeats. That lets me ask a sharper question than "sorted vs random": **how long a pattern can the predictor actually memorize?**

There's one trap before running anything. A modern compiler at `-O2` or `-O3` will often quietly turn this branch into a `cmov` or vectorize the whole loop, and then you won't see any difference at all (more on that in section 6). To force a real conditional jump, I compiled the baseline with GCC like this:

```bash
gcc -O1 -fno-if-conversion -fno-if-conversion2 -fno-tree-vectorize -o bp bp.c
```

Always check that the branch survived:

```bash
objdump -d --no-show-raw-insn bp | grep -A20 '<sum_branchy>:'
```

You want to see a `cmp $0x7f,...` followed by a conditional jump like `jbe`/`jle` that skips the `add`. If you see `cmov` instead, the compiler already got there first.

---

## 2. What the CPU Is Actually Doing

A modern x86 core doesn't run one instruction at a time. It has a pipeline 15–20 stages deep and keeps a window of a few hundred instructions in flight. To keep that window full, it has to fetch instructions *before* it knows how earlier branches resolve. So it guesses, runs ahead speculatively, and if the guess was wrong it throws away all the speculative work and restarts from the correct path.

That throw-away-and-restart is the **misprediction penalty**, and the number usually quoted is roughly 15–20 cycles on recent Intel and AMD cores. The loop body itself costs around one to two cycles per element when everything goes well.

So a rough cost model per element is:

$$
T \approx c_0 + m \cdot P_{\text{miss}}
$$

where $c_0$ is the ideal cost of the body, $m$ is the probability that this element's branch is mispredicted, and $P_{\text{miss}}$ is the penalty in cycles.

For random bytes, `a[i] >= 128` is a fair coin. No predictor can beat a fair coin, so the best it can do is $m \approx 0.5$. With $c_0 \approx 1.5$ and $P_{\text{miss}} \approx 16$ (rough, illustrative values):

$$
T_{\text{random}} \approx 1.5 + 0.5 \cdot 16 = 9.5 \text{ cycles}, \qquad T_{\text{sorted}} \approx 1.5 \text{ cycles}
$$

That's a ratio of about $6\times$, and that's where the title comes from. Sorted data makes the branch "not taken" for the first half of the array and "taken" for the second half. The predictor gets it wrong about once at the switch point and right for the other 16 million elements.

**The CPU isn't doing less work on sorted data. It's doing less work it has to throw away.**

---

## 3. Measuring It with perf stat

Wall-clock time tells you *that* something is slow. `perf stat` reads the hardware performance counters and tells you *why*. On Arch it's just `pacman -S perf`, and you may need to lower `kernel.perf_event_paranoid` to read counters as a normal user:

```bash
sudo sysctl kernel.perf_event_paranoid=1
perf stat -e cycles,instructions,branches,branch-misses ./bp random
perf stat -e cycles,instructions,branches,branch-misses ./bp sorted
```

What you're looking for:

- **`instructions`** should be almost identical between the two runs. Same code, same work.
- **`branch-misses`** will be wildly different.
- **IPC** (instructions / cycles), which perf prints next to `instructions`, will collapse on random data.

There's a detail that confused me the first time I read the output. perf reports branch misses as a percentage of *all* branches. Each iteration has two branches: the data-dependent `if`, and the loop back-edge `i < n`, which is predicted essentially perfectly. So if the `if` misses 50% of the time, perf shows a miss rate of about

$$
\frac{0.5 \cdot N}{2N} = 25\%
$$

If you see something around 25% on random data and something near 0% on sorted data, the model from section 2 is working exactly as described. It's also a good sanity check that the compiler didn't remove your branch: if random data shows ~0% misses, go back and read the `objdump`.

For a cleaner number, divide total misses by $N \cdot \text{REPS}$ to get misses per element. That number goes straight into the cost model.

---

## 4. What the Predictor Can Learn

This is the part I found most fun. Old textbook predictors were 2-bit saturating counters per branch: "this branch was taken the last few times, so guess taken". A counter like that handles sorted data perfectly and anything periodic badly.

Modern cores use much smarter predictors, TAGE-like designs that index into tables using the **global history** of recent branch outcomes, with several history lengths at once. In practice that means a branch can be predicted from the pattern of the last dozens to hundreds of outcomes, not just its own recent average.

So I swept the period:

```bash
for p in 2 4 8 16 32 64 128 256 512 1024 4096 65536; do
  printf "P=%-6s " $p
  perf stat -x, -e branches,branch-misses ./bp period$p 2>&1 >/dev/null \
    | awk -F, '{v[$3]=$1} END {printf "miss=%.2f%%\n", 100*v["branch-misses"]/v["branches"]}'
done
```

The *shape* of the result is what matters, and it's consistent across the machines people usually test on, even if the exact breakpoints aren't:

| Input | What the predictor sees | Expected miss rate (of all branches) |
|---|---|---|
| sorted | one switch in 16M | ~0% |
| period 2–32 | short repeating history | ~0%, fully learned |
| period in the hundreds | history starts to get too long | climbs gradually |
| period 4096+ | effectively random | ~25% |
| random | fair coin | ~25% |

*(This table is the expected shape, not a measured result. Run the loop above to get your CPU's real numbers. Where the cliff lands depends on the microarchitecture's history lengths and table sizes.)*

**A period-16 random pattern is "random" to a human and trivially predictable to the CPU.** Somewhere past a few hundred, the predictor runs out of history and table capacity, and performance drops back to coin-flip level. The exact cliff is basically a fingerprint of your microarchitecture.

---

## 5. Killing the Branch

If the data is unpredictable and you can't (or don't want to) sort it, the other option is to remove the branch. There's then nothing to predict and nothing to mispredict. Instead of *choosing* whether to add, we always add, and make the value zero when it shouldn't count.

### 5.1 The mask trick

In C, `(a[i] >= 128)` is `0` or `1`. Negate it and you get `0` or `-1`, and `-1` is all ones in two's complement. AND that with the value:

```c
__attribute__((noinline))
long long sum_mask(const uint8_t *a, int n) {
  long long sum = 0;
  for (int i = 0; i < n; i++) {
    int mask = -(a[i] >= 128);
    sum += a[i] & mask;
  }
  return sum;
}
```

$$
x \,\&\, \underbrace{(-[x \ge 128])}_{\texttt{0x00..0} \text{ or } \texttt{0xFF..F}} =
\begin{cases} x & x \ge 128 \\ 0 & x < 128 \end{cases}
$$

The comparison compiles to `setae` (set a byte register from the flags), which is a plain data operation and not a jump.

### 5.2 The shift trick

For `uint8_t` there's an even cuter version. The top bit of a byte is 1 exactly when the byte is $\ge 128$, so `x >> 7` is already the 0/1 condition:

```c
__attribute__((noinline))
long long sum_shift(const uint8_t *a, int n) {
  long long sum = 0;
  for (int i = 0; i < n; i++) {
    sum += (a[i] >> 7) * a[i];
  }
  return sum;
}
```

A multiply by 0 or 1 looks wasteful, but integer multiply has a latency of about 3 cycles and is fully pipelined, which is much cheaper than paying a misprediction penalty half the time. The compiler may also turn it into a mask on its own.

### 5.3 cmov by hand

x86 has an instruction made for this: `cmov`, a conditional move. It always executes, reads both operands, and writes the destination only if the flags say so. There's no jump, so there's nothing to predict. To be sure the compiler can't "help", I wrote it in inline asm:

```c
__attribute__((noinline))
long long sum_cmov(const uint8_t *a, int n) {
  long long sum = 0;
  long long zero = 0;
  for (int i = 0; i < n; i++) {
    long long x = a[i];
    long long add = x;
    __asm__("cmpq $128, %[x]\n\t"
            "cmovb %[zero], %[add]"
            : [add] "+r"(add)
            : [x] "r"(x), [zero] "r"(zero)
            : "cc");
    sum += add;
  }
  return sum;
}
```

`cmpq $128, x` computes $x - 128$ and sets the flags. `cmovb` ("move if below", unsigned) replaces `add` with zero when $x < 128$. AT&T syntax puts the source first, which I mess up roughly every second time I write it.

Add `mask`, `shift` and `cmov` as modes in `main` (dispatch on `argv[2]` with a function pointer) and rerun `perf stat` on all inputs. What you should see: **all three branchless versions run at the same speed on sorted, random and patterned data, and their branch-miss count drops to roughly one per pass** (the final loop exit). They'll be a bit slower than the branchy version on sorted data and much faster on random data.

---

## 6. The Compiler Already Knows

Next I dropped my anti-optimization flags and compiled the original `sum_branchy` normally, at `-O2` and then `-O3`, with both GCC and Clang. The quickest way to see what happens is [Compiler Explorer](https://godbolt.org), or locally:

```bash
gcc -O2 -S -o - bp.c | grep -A25 'sum_branchy:'
gcc -O3 -S -o - bp.c | grep -A40 'sum_branchy:'
clang -O2 -S -o - bp.c | grep -A40 'sum_branchy:'
```

Depending on compiler version, you'll typically see one of these:

- **if-conversion**: the `if` becomes `cmov`, which is exactly my section 5.3, written for me. GCC calls this pass `if-conversion`, which is why I had to disable it explicitly.
- **vectorization**: at `-O3` (and at `-O2` on GCC 12+, which enabled a cheap version of the vectorizer by default), the loop gets rewritten with SIMD. It compares 16 or 32 bytes at once with `pcmpgtb`/`vpcmpgtb`, ANDs with the resulting mask, and widens and accumulates. That's the mask trick from 5.1, done 32 elements at a time. Clang is especially eager here.
- **an actual branch**: this still happens when the body is too complex, has side effects, or the compiler's heuristics guess the branch is predictable.

In the vectorized case the sorted/random gap simply disappears. That's why the classic "why is processing a sorted array faster?" demo often doesn't reproduce on a modern toolchain unless you sabotage the optimizer the way I did in section 1.

**So the honest answer to "should I write branchless code by hand?" is: first look at what your compiler emits.** A lot of the time it already did it, and did it better.

Where hand-written branchless code still matters:

- The `if` guards a **side effect**, like a store or a function call. The compiler can't speculatively execute a store that might not be allowed to happen, so it keeps the branch. You can restructure it yourself, for example by always writing to the array and only advancing the index conditionally (`out[k] = x; k += (x >= 128);`), which is the standard branchless filter.
- **Search loops** like binary search, where every comparison is a coin flip by design. A branchless binary search with a `cmov`-friendly `base = (a[mid] < key) ? mid : base;` is a well-known win on large arrays.
- **Competitive programming judges** with older GCC versions and `-O2`, where you don't control the flags.

---

## 7. When Branchless Loses

Branchless code isn't free, and it would be dishonest to only show it winning.

**A predicted branch breaks a dependency, and `cmov` creates one.** When the predictor is right, the CPU doesn't wait for the comparison. It runs ahead on the guessed path, and the comparison only verifies the guess later. A `cmov` has to wait for both of its inputs and the flags before it produces a result. In a loop where the next iteration depends on that result (a linked-list walk, or a binary search's `base`), this turns a prediction into a real latency chain.

That gives a simple rule of thumb:

$$
\text{branch wins} \iff m \cdot P_{\text{miss}} < \text{extra cost of computing both sides}
$$

If the branch is 99% predictable ($m = 0.01$), the expected misprediction cost per iteration is about $0.16$ cycles, and pretty much any branchless rewrite costs more than that. If the branch is a coin flip, it costs around 8 cycles per iteration, and computing both sides is almost always cheaper. That's also why `__builtin_expect` and C++20 `[[likely]]` don't fix unpredictable branches. They change code layout and hint the static guess, but they can't make a coin flip predictable.

Sorting has a cost too. Sorting 16M bytes to make one pass faster is a terrible trade (a counting sort would be the reasonable way to do it, and even that reads the whole array). It only pays off if you're going to run the loop over the same data many times.

---

## Takeaway

What surprised me most wasn't the 6x gap. It was how *good* the predictor is. It learns random-looking patterns dozens of elements long without breaking a sweat, and it only gives up when the data really carries no information. When the CPU is fast, it's often because it's guessing well. When it's slow, it's often because your data gave it nothing to guess from.

My process now is: measure with `perf stat -e branches,branch-misses` before touching anything, read the assembly before writing anything clever, and only go branchless by hand when the branch is truly unpredictable *and* the compiler refused to do it for me. Most of the time the compiler has already done it.
{% endraw %}
