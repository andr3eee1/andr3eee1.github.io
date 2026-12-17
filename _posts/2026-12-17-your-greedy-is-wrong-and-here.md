---
layout: post
title: Your Greedy Is Wrong and Here Is the Counterexample - Stress Testing CP Solutions
description: A hands-on guide to building a generator, brute force and checker loop in bash and Python that finds and shrinks the smallest input breaking your greedy.
date: 2026-12-17 08:07:13 +0200
categories:
- Algorithms
- Competitive Programming
tags:
- competitive programming
- stress testing
- greedy
- bash
- python
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='laIBg3v3rQo' %}

<!-- /autoblogger:video -->

{% raw %}
Anyone who has practiced greedy problems knows this moment. You read the statement, an idea shows up almost immediately, you code it in ten minutes, it passes all three samples, you submit, and the verdict comes back: **Wrong Answer on test 7**.

Then you stare at the code. It looks right. The idea *feels* right. You can't see test 7, and every case you make up by hand passes, because the cases you make up come from the same intuition that produced the bug.

The fix is to stop trusting your intuition and let the computer search for the counterexample. In this post I build the setup I use for that, step by step: a **random generator**, a **brute force** that's obviously correct, a **checker**, and a loop that runs them against your solution until something breaks. Then I go further and **shrink** the failing input automatically, so you don't get a 50-line test. You get the smallest input that breaks your solution.

---

## 1. The Victim - A Greedy That Looks Correct

I need a solution to break, so here's a classic problem:

> Given $n$ closed intervals $[l_i, r_i]$, choose the maximum number of them such that no two chosen intervals intersect.

Two closed intervals $[a, b]$ and $[c, d]$ intersect exactly when $a \le d$ and $c \le b$. Remember that condition, it shows up in every piece of code below.

Here's the greedy that seems obvious: **short intervals block less of the line, so take the shortest ones first.** Sort by length, walk through them, and keep an interval if it doesn't clash with anything already taken.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 5005;
int l[MAXN], r[MAXN], ord_[MAXN];
bool taken[MAXN];

int main() {
  int n;
  scanf("%d", &n);
  for (int i = 0; i < n; i++) {
    scanf("%d %d", &l[i], &r[i]);
    ord_[i] = i;
  }
  // shortest first: short intervals "waste" less of the line
  sort(ord_, ord_ + n, [](int a, int b) {
    return r[a] - l[a] < r[b] - l[b];
  });
  int cnt = 0;
  for (int k = 0; k < n; k++) {
    int i = ord_[k];
    bool ok = true;
    for (int j = 0; j < n; j++) {
      if (taken[j] && l[i] <= r[j] && l[j] <= r[i]) {
        ok = false;
        break;
      }
    }
    if (ok) {
      taken[i] = true;
      cnt++;
    }
  }
  printf("%d\n", cnt);
  return 0;
}
```

It's $O(n^2)$ for simplicity, which doesn't matter here. What matters is that **the idea is wrong**, and the goal is to have the machine prove it instead of me.

---

## 2. The Brute Force - Slow, Stupid and Trustworthy

A brute force has exactly one job: be correct. Speed doesn't matter. Elegance doesn't matter. It should be so dumb that you can check it by reading it once.

For this problem, the dumbest correct approach is to try every subset of intervals, keep the ones where no pair intersects, and take the biggest. That's $2^n$ subsets with $O(n^2)$ work each:

$$T(n) = O(2^n \cdot n^2)$$

For $n = 6$ that's $64 \cdot 36 \approx 2300$ operations, basically free. Since stress tests use tiny inputs anyway, exponential time is completely fine.

```cpp
#include <bits/stdc++.h>
using namespace std;

int l[20], r[20];

int main() {
  int n;
  scanf("%d", &n);
  for (int i = 0; i < n; i++) {
    scanf("%d %d", &l[i], &r[i]);
  }
  int best = 0;
  for (int mask = 0; mask < (1 << n); mask++) {
    bool ok = true;
    for (int i = 0; i < n && ok; i++) {
      for (int j = i + 1; j < n && ok; j++) {
        bool both = (mask >> i & 1) && (mask >> j & 1);
        if (both && l[i] <= r[j] && l[j] <= r[i]) {
          ok = false;
        }
      }
    }
    if (ok) {
      best = max(best, __builtin_popcount(mask));
    }
  }
  printf("%d\n", best);
  return 0;
}
```

**The brute force must not share any ideas with the solution you're testing.** If both of them rely on the same wrong observation ("we can always sort by X"), they'll agree on wrong answers and the stress test will tell you everything's fine. Enumerating every subset doesn't depend on any observation, and that's the point.

---

## 3. The Generator - Small, Seeded, Reproducible

The generator prints one random test. Two rules I always follow:

1. **Take the seed as an argument.** When a test fails, `python3 gen.py 4817` regenerates it exactly. Without a seed, a failure you can't reproduce is a failure you can't debug.
2. **Keep everything tiny.** Small $n$, small coordinates. Bugs in greedy solutions almost always come from a specific *structure* (one interval sitting between two others), and with coordinates in $[1, 10]$ collisions and touching endpoints happen all the time. With coordinates up to $10^9$ they basically never happen, and touching endpoints are exactly the edge case you want covered.

```python
import random
import sys

seed = int(sys.argv[1])
max_n = int(sys.argv[2])
max_c = int(sys.argv[3])
rng = random.Random(seed)

n = rng.randint(1, max_n)
print(n)
for _ in range(n):
  a = rng.randint(1, max_c)
  b = rng.randint(1, max_c)
  if a > b:
    a, b = b, a
  print(a, b)
```

I use a local `random.Random(seed)` instead of the global `random.seed` out of habit. Once you start generating several things in one script, a separate generator object keeps things from drifting in confusing ways.

---

## 4. The Bash Loop - The Ten-Line Version

This is the minimum viable stress tester. Compile both programs, then loop forever: generate a test, run both, compare. Stop at the first mismatch.

```bash
#!/usr/bin/env bash
set -e
g++ -O2 -fsanitize=address,undefined -o greedy greedy.cpp
g++ -O2 -o brute brute.cpp

for ((i = 1; ; i++)); do
  python3 gen.py "$i" 6 10 > in.txt
  timeout 2 ./greedy < in.txt > out_greedy.txt
  timeout 2 ./brute < in.txt > out_brute.txt
  if ! cmp -s out_greedy.txt out_brute.txt; then
    echo "Mismatch on seed $i"
    cat in.txt
    echo "greedy: $(cat out_greedy.txt)"
    echo "brute:  $(cat out_brute.txt)"
    exit 1
  fi
  if ((i % 200 == 0)); then
    echo "ok: $i tests"
  fi
done
```

A few details here took me a while to start doing consistently:

- **`-fsanitize=address,undefined`** on the solution. A stress test is also a free fuzzer: out-of-bounds reads that happen to give the right answer on your machine get caught right away instead of turning into a mysterious WA on the judge.
- **`timeout 2`** so an infinite loop in either program kills the run instead of silently hanging it. Combined with `set -e`, a timeout ends the script, and that's also a bug report.
- **`cmp -s`** compares bytes. If your output can differ in whitespace, compare `$(cat ...)` strings instead, or use a checker (section 6).

For this greedy the loop stops almost immediately, usually within the first few dozen seeds (the exact seed depends on the generator, so run it yourself). The input it prints, though, is whatever random mess that seed produced: six intervals that overlap in some tangled way, and you still have to figure out *why* it fails.

Which brings me to the part I actually care about.

---

## 5. Shrinking - From "Some Failing Input" to "The Smallest Failing Input"

A random failing test is evidence. A *minimal* failing test is an explanation. So once I find a failure, I want the script to keep simplifying it for as long as it still fails.

The idea comes from property-based testing tools like Hypothesis and QuickCheck, but the basic version takes about 40 lines:

1. Try deleting each interval. If the test still fails without it, delete it for good and start over.
2. If no deletion works, try moving each interval one step toward $1$ (shift it left, or shrink it from the right). Keep any change that still fails.
3. Stop when no single change keeps it failing.

Every accepted step lowers either the number of intervals or the sum of all coordinates. Both are non-negative integers, so the loop always terminates.

```python
import random
import subprocess

def run(binary, data):
  res = subprocess.run([binary], input=data, capture_output=True,
                       text=True, timeout=2)
  return res.stdout.strip()

def fmt(iv):
  lines = [str(len(iv))]
  for a, b in iv:
    lines.append(f"{a} {b}")
  return "\n".join(lines) + "\n"

def fails(iv):
  data = fmt(iv)
  return run("./greedy", data) != run("./brute", data)

def shrink(iv):
  changed = True
  while changed:
    changed = False
    # 1. try to drop a whole interval
    for i in range(len(iv)):
      cand = iv[:i] + iv[i + 1:]
      if cand and fails(cand):
        iv = cand
        changed = True
        break
    if changed:
      continue
    # 2. try to pull one interval a step closer to 1
    for i in range(len(iv)):
      a, b = iv[i]
      for na, nb in ((a - 1, b - 1), (a, b - 1)):
        if na >= 1 and na <= nb:
          cand = iv[:i] + [(na, nb)] + iv[i + 1:]
          if fails(cand):
            iv = cand
            changed = True
            break
      if changed:
        break
  return iv

def main():
  seed = 0
  while True:
    seed += 1
    rng = random.Random(seed)
    n = rng.randint(1, 6)
    iv = []
    for _ in range(n):
      a = rng.randint(1, 12)
      b = rng.randint(1, 12)
      iv.append((min(a, b), max(a, b)))
    if fails(iv):
      print(f"seed {seed} breaks it, shrinking...")
      small = shrink(iv)
      data = fmt(small)
      print(data, end="")
      print("greedy:", run("./greedy", data), "brute:", run("./brute", data))
      return

main()
```

Moving everything into Python costs some speed, since each `subprocess.run` has a few milliseconds of overhead. But it gets you a structured representation of the test, which the bash version can't give you. A lot of the time I use both: bash to find a failure fast, Python to shrink it.

So what does the shrunk counterexample look like? We can work out its shape ahead of time. If greedy is going to be wrong, some short interval $B$ has to block two longer intervals $A$ and $C$ that don't intersect each other. If $B$ were a single point $[p, p]$, then both $A$ and $C$ would contain $p$ and would intersect each other, so $B$ needs length at least $1$. That gives $B = [p, p+1]$ with $A$ ending at $p$ and $C$ starting at $p + 1$. For both of them to be strictly longer than $B$ they need length $2$, and with $p = 3$:

```text
3
1 3
3 4
4 6
```

Greedy takes $[3, 4]$ first (length $1$), and now both $[1, 3]$ and $[4, 6]$ clash with it, so greedy answers $1$. The optimum is $\{[1, 3], [4, 6]\}$ with answer $2$. **One short interval sitting on the boundary between two long ones**, and that's the whole bug.

You can also get a version where all three intervals have the same length, like `2 3`, `1 2`, `3 4`. Then everything comes down to how the sort breaks ties: the order of equal elements is unspecified (`std::sort` isn't stable), so whether `[2, 3]` ends up first is an implementation detail. If the shrinker gives you that one, it's found **two** problems: the length heuristic is wrong, *and* your code depends on unspecified tie order. Either way, three intervals is the floor. With $n \le 2$ the greedy is always optimal, because it takes the shortest interval and then takes the other one if it fits, which is exactly what the optimum does.

---

## 6. The Checker - When There's More Than One Right Answer

Comparing outputs byte by byte only works when the answer is unique. Most real problems say something like "print the number of intervals, then their indices", and there can be many correct sets. Then the brute force and your solution can legitimately disagree on the indices while both being correct.

The fix is a **checker**: instead of comparing outputs, it *validates* your output against the input, and only uses the brute force for the one number that has to match, the optimal count.

```python
import sys

def read_ints(path):
  with open(path) as f:
    return list(map(int, f.read().split()))

inp = read_ints(sys.argv[1])
out = read_ints(sys.argv[2])
best = read_ints(sys.argv[3])[0]

n = inp[0]
iv = []
for i in range(n):
  iv.append((inp[1 + 2 * i], inp[2 + 2 * i]))

k = out[0]
picked = out[1:]
if len(picked) != k:
  print(f"claimed {k} intervals, printed {len(picked)}")
  sys.exit(1)
if len(set(picked)) != k or any(p < 1 or p > n for p in picked):
  print("bad or repeated index")
  sys.exit(1)
for x in range(k):
  for y in range(x + 1, k):
    a, b = iv[picked[x] - 1]
    c, d = iv[picked[y] - 1]
    if a <= d and c <= b:
      print(f"intervals {picked[x]} and {picked[y]} intersect")
      sys.exit(1)
if k != best:
  print(f"valid set, but size {k} instead of {best}")
  sys.exit(1)
```

In the bash loop, swap the `cmp` line for `python3 checker.py in.txt out_greedy.txt out_brute.txt`, and the exit code decides pass or fail. The messages also tell you *what kind* of wrong you are: an invalid answer (a bug in the implementation) is a very different problem from a valid but suboptimal one (a bug in the idea).

---

## 7. Fixing It, and Proving the Fix

The correct greedy sorts by **right endpoint**, not by length. The exchange argument behind it is short enough to write out fully.

Let $g$ be the interval with the smallest right endpoint, and take any optimal solution $O$ whose leftmost interval is $o$. By the choice of $g$, $r_g \le r_o$. Every other interval in $O$ starts after $r_o$, so it also starts after $r_g$. That means swapping $o$ for $g$ keeps the set non-intersecting and keeps its size. So **some optimal solution starts with $g$**. Remove everything that intersects $g$ and apply the same argument to what's left.

Notice what the argument depends on: *ending early leaves the most room for everything after*. Length never shows up anywhere in it, which is exactly why "shortest first" was a guess and not a proof.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 200005;
int l[MAXN], r[MAXN], ord_[MAXN];

int main() {
  int n;
  scanf("%d", &n);
  for (int i = 0; i < n; i++) {
    scanf("%d %d", &l[i], &r[i]);
    ord_[i] = i;
  }
  sort(ord_, ord_ + n, [](int a, int b) {
    return r[a] < r[b];
  });
  int cnt = 0;
  long long last = LLONG_MIN;
  for (int k = 0; k < n; k++) {
    int i = ord_[k];
    if (l[i] > last) {
      cnt++;
      last = r[i];
    }
  }
  printf("%d\n", cnt);
  return 0;
}
```

It's $O(n \log n)$, and it uses `l[i] > last` (strictly greater) because the intervals are closed and touching endpoints count as intersecting. That one character is precisely the kind of off-by-one the small-coordinate generator is built to catch. If you write `>=` here, the stress loop finds a counterexample like `[1, 2], [2, 3]` almost immediately.

Then the most important step: **run the stress test on the fix too.** Not for a few seconds, but for a few thousand seeds at several size settings (say `6 10`, then `10 30`). A proof on paper and a quiet stress test together beat either one alone, since the proof covers the idea and the stress test covers your typing.

---

## Takeaway

What took me longest to accept is that **"it feels right" doesn't count as a proof, and neither do three samples passing.** Greedy solutions are the worst offenders because the wrong ones are so convincing.

The whole setup (generator, brute force, loop, checker, shrinker) fits in about 150 lines, and once it's in a template folder, setting it up for a new problem takes five minutes. Those five minutes are often cheaper than one more penalty submission, and much cheaper than an hour of staring at code that "obviously works".

The shrinker is the part I'd suggest building even if you skip everything else. A random failing test only tells you *that* you're wrong, but a three-interval counterexample usually also tells you *why*.
{% endraw %}
