---
layout: post
title: Your Hash Table Is Not O(1) - Breaking unordered_map With Anti-Hash Tests
description: I read libstdc++'s bucket counts to craft inputs that turn unordered_map quadratic, then fix it with a seeded splitmix64 custom hash.
date: 2026-11-29 21:58:06 +0200
categories:
- Algorithms
- Competitive Programming
tags:
- cpp
- hashing
- unordered-map
- competitive-programming
- anti-hash
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='J79U3Jk-rLE' %}

<!-- /autoblogger:video -->

{% raw %}
Every competitive programmer has written this line at some point:

```cpp
std::unordered_map<long long, int> cnt;
```

It feels like a free upgrade over `std::map`. $O(1)$ instead of $O(\log n)$, same syntax, done. I used it the same way for a long time, until I kept running into Codeforces comment threads where someone's accepted solution got hacked with a single test and went from 200 ms to "Time limit exceeded on test 47". The hacked solution always had an `unordered_map` in it.

Reading about it only got me so far. I wanted to see it break, so I set out to do it myself: work out how libstdc++ picks its bucket counts, write a generator that dumps every key into the same bucket, measure the damage, and then fix it properly.

**Spoiler: the $O(1)$ was never a promise. It's an average over inputs that nobody picked on purpose.**

---

## 1. O(1) Is an Expectation, Not a Guarantee

A chained hash table is an array of $m$ buckets. Each bucket is a linked list. To insert or look up a key $x$, you compute $h(x)$, go to bucket $h(x) \bmod m$, and walk that list comparing keys.

If the hash spreads $n$ keys evenly, every bucket holds about $\alpha = n / m$ elements (the *load factor*). libstdc++ keeps $\alpha \le 1$ by rehashing, so a lookup walks about one node on average. That's the $O(1)$.

Now suppose an adversary chooses the keys. If all $n$ keys land in the same bucket, the $j$-th insertion has to scan the $j - 1$ keys already there (it has to check the key isn't a duplicate). The total work is

$$\sum_{j=1}^{n} (j - 1) = \frac{n(n-1)}{2}$$

For $n = 2 \cdot 10^5$ that's about $2 \cdot 10^{10}$ key comparisons. At a generous $10^9$ simple operations per second, you're looking at tens of seconds against a 1-2 second limit. A hash table under attack is just a linked list with extra steps.

The only question left is whether an adversary *can* pick such keys. With libstdc++, it's surprisingly easy.

---

## 2. What libstdc++ Actually Does With Your Integers

Two implementation details make the attack possible.

**Detail one: `std::hash` for integers is the identity function.** In libstdc++, `std::hash<long long>{}(x)` just returns `static_cast<size_t>(x)`. No mixing, no scrambling. Key `42` hashes to `42`.

**Detail two: bucket counts are primes from a fixed table.** The rehash policy (`_Prime_rehash_policy`) keeps the max load factor at 1.0. When the element count is about to exceed the bucket count, it roughly doubles the bucket count and rounds up to the next prime from a hardcoded list baked into the library.

Put those together and the bucket index of key $x$ is just

$$\text{bucket}(x) = x \bmod P$$

where $P$ is whatever prime the table currently uses. If I know $P$, then every multiple of $P$ goes to bucket 0:

$$kP \bmod P = 0 \quad \text{for every integer } k$$

And because the prime list and the growth rule are deterministic, $P$ depends **only on how many elements are in the map**, not on the values. Insert $n$ distinct keys into a default-constructed map and you always end up with the same bucket counts, on the same compiler version.

---

## 3. Reading the Bucket Sizes Instead of Guessing Them

You can find "magic primes" for this attack posted online, but they change between GCC versions, and I didn't want to copy numbers I couldn't check. The better approach is to ask the library directly. `bucket_count()` is public, so I just insert $n$ keys and print every time the count changes:

```cpp
#include <cstdio>
#include <cstdlib>
#include <unordered_map>

int main(int argc, char **argv) {
  long long n = atoll(argv[1]);
  std::unordered_map<long long, int> m;
  size_t last = m.bucket_count();
  printf("size=0 buckets=%zu\n", last);
  for (long long i = 0; i < n; i++) {
    m[i] = 1;
    if (m.bucket_count() != last) {
      last = m.bucket_count();
      printf("size=%zu buckets=%zu\n", m.size(), last);
    }
  }
  return 0;
}
```

```bash
g++ -O2 -o probe probe.cpp
./probe 200000
```

The output is a short list of growing primes, each roughly double the one before. Two lines matter:

- the **last** bucket count $P$, which is the table's size when insertion finishes;
- the **size** $k_0$ at which that last rehash happened.

Compile this with the *same* compiler and flags the judge uses. Different libstdc++ versions have shipped different prime tables, so a test built against one version may do nothing to another. Reading the actual value is safer than trusting a number from a blog post (including this one).

---

## 4. Writing the Anti-Hash Generator

With $P$ in hand, the generator is almost insultingly simple: output the first $n$ multiples of $P$.

```cpp
#include <cstdio>
#include <cstdlib>

int main(int argc, char **argv) {
  long long n = atoll(argv[1]);
  long long p = atoll(argv[2]);
  printf("%lld\n", n);
  for (long long i = 1; i <= n; i++) {
    printf("%lld ", p * i);
  }
  printf("\n");
  return 0;
}
```

One subtlety confused me at first. While the map is still small, the multiples of $P$ **don't** collide, because the table is using a smaller prime $Q$ and $kP \bmod Q$ is spread out pretty well. The trap only springs at the last rehash. When the table grows to $P$ buckets at size $k_0$, every key already inside gets re-bucketed into bucket 0 at once. From then on, every new insertion scans the whole chain.

So the real cost is the tail of the sum:

$$\sum_{j=k_0}^{n} j \approx \frac{n^2 - k_0^2}{2}$$

Since the table roughly doubles, $k_0$ ends up somewhere around $n/2$ or a bit higher, depending on where the primes fall. Even if $k_0 = n/2$, that's still $\frac{3}{8}n^2$, which for $n = 2 \cdot 10^5$ is about $1.5 \cdot 10^{10}$ comparisons. Losing a constant factor doesn't save you from a quadratic.

There's a smarter variant too: if the solution calls `reserve(n)` first, the table jumps straight to its final prime. That makes the attack *stronger*, since every insertion collides from the very first key. You just probe with `reserve` included to read the right $P$.

---

## 5. When the Problem Says Values Are at Most $10^9$

This is where I hit the first wall. $P$ is on the order of $n$, so $P \cdot n$ is on the order of $n^2 \approx 4 \cdot 10^{10}$. That doesn't fit in `int`, and it breaks a typical constraint like $a_i \le 10^9$. You only get about $10^9 / P$ legal multiples, a few thousand, and a few thousand squared is nothing.

The fix is to stop relying on insertions and **attack the lookups instead**. Every `find`, `count` or `operator[]` on a key that hashes to bucket 0 walks the entire chain, even when the key isn't there. So the shape of a capped test is:

1. Insert the $c \approx 10^9 / P$ legal multiples of $P$, which all land in bucket 0.
2. Spend the rest of the input on queries for keys that also land in bucket 0.

If there are $q$ queries, the cost is about $q \cdot c$. With $c$ in the thousands and $q = 2 \cdot 10^5$, you're back up near $10^9$ comparisons, each one a pointer chase through scattered heap nodes. That's often enough on its own, and much worse if the solution queries in a loop.

**The general lesson: you need a long chain and a lot of reasons to walk it, and the two multiply.**

One catch for the attacker: step 1 has to leave the table at bucket count $P$. If the map only holds $c$ elements, its bucket count is the prime for size $c$, not for size $n$. So you probe with $c$ and use *that* prime, which makes $c$ larger relative to the value cap, and that helps.

---

## 6. Measuring the Damage

I don't trust "it should be slow" without a stopwatch, so here's the harness. It runs the same insertion loop on sequential keys and on the attack keys:

```cpp
#include <chrono>
#include <cstdio>
#include <cstdlib>
#include <unordered_map>

const int MAXN = 200000;
long long keys[MAXN];

template <class Map>
double timeInserts(Map &m, int n) {
  auto t0 = std::chrono::steady_clock::now();
  for (int i = 0; i < n; i++) {
    m[keys[i]]++;
  }
  auto t1 = std::chrono::steady_clock::now();
  return std::chrono::duration<double>(t1 - t0).count();
}

int main(int argc, char **argv) {
  int n = atoi(argv[1]);
  long long p = atoll(argv[2]);

  for (int i = 0; i < n; i++) {
    keys[i] = i + 1;
  }
  std::unordered_map<long long, int> seq;
  double tSeq = timeInserts(seq, n);

  for (int i = 0; i < n; i++) {
    keys[i] = p * (i + 1);
  }
  std::unordered_map<long long, int> bad;
  double tBad = timeInserts(bad, n);

  printf("sequential: %.3fs\n", tSeq);
  printf("attack:     %.3fs\n", tBad);
  printf("final buckets: %zu, keys in bucket 0: %zu\n",
         bad.bucket_count(), bad.bucket_size(0));
  return 0;
}
```

The last line is my favorite sanity check: `bucket_size(0)` should report the entire map sitting in one bucket. If it doesn't, the $P$ you probed doesn't match this compiler.

I'm not going to quote exact timings, because they depend on the CPU, the GCC version and the cache. Run it yourself with `-O2` and the gap is impossible to miss. The sequential run finishes almost instantly, and the attack run takes long enough that you'll start wondering whether it hung. The comparison count from Section 4 tells you what to expect: about $10^{10}$ against about $10^5$. That's five orders of magnitude.

Fun detail: the sequential keys are actually the *best* possible input for an identity hash. Keys $1, 2, 3, \ldots$ go to buckets $1, 2, 3, \ldots$ with zero collisions. That's part of why `unordered_map` looks so good on random tests. Its weakest input is just as structured as its strongest one.

---

## 7. The Defense - A Seeded splitmix64 Hash

The attack depends on two things: the attacker can **predict** the hash, and the hash keeps the **structure** of the keys (multiples of $P$ stay multiples of $P$). A good custom hash breaks both.

```cpp
#include <chrono>
#include <cstdint>
#include <unordered_map>

struct SplitMixHash {
  static uint64_t splitmix64(uint64_t x) {
    x += 0x9e3779b97f4a7c15ULL;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
  }

  size_t operator()(uint64_t x) const {
    static const uint64_t SEED =
      std::chrono::steady_clock::now().time_since_epoch().count();
    return splitmix64(x + SEED);
  }
};

std::unordered_map<long long, int, SplitMixHash> cnt;
```

Why this specific function? `splitmix64` is the output mixer of Sebastiano Vigna's SplitMix64 generator, and it has two properties that matter here:

- **It's a bijection on 64-bit integers.** Adding a constant, xor-shifting ($x \oplus (x \gg k)$) and multiplying by an odd constant are each invertible mod $2^{64}$, so a chain of them is too. Distinct keys always get distinct hashes, and the only collisions left come from the final `% P`.
- **It avalanches.** Flipping one input bit flips about half of the output bits. Multiples of $P$ come out looking like unrelated random 64-bit numbers, so their residues mod $P$ are spread out.

But mixing alone isn't enough. If the function were fixed, an attacker could just invert it: pick the bucket-0 values they want and run splitmix64 backwards to get the keys. That's what the **seed** is for. The seed comes from the clock at runtime, so the hash changes on every run, and nobody can precompute a test against a function they don't know yet. The attacker would have to beat a random hash function, and in expectation every bucket goes back to holding $\alpha \le 1$ elements.

Two practical notes from my own tinkering:

- **Pairs and custom keys:** hash each part, then combine them, e.g. `splitmix64(a + SEED) ^ (splitmix64(b + SEED) >> 1)`. A naive `a * BIG + b` with the identity hash puts the structure straight back in.
- **Cost:** you pay for a few multiplies and shifts per operation. On normal inputs the seeded map is in the same ballpark as the default one, but measure on your own judge instead of trusting my "ballpark". Plug `SplitMixHash` into the harness above as a third map and compare.

Rerun the harness with the custom hash and the attack keys behave just like sequential ones. `bucket_size(0)` drops back to 0 or 1.

---

## 8. What I Took Away From Breaking It

A few things stuck with me after this.

**Complexity claims hide a probability distribution.** "Average $O(1)$" quietly assumes the keys are random relative to the hash. In a contest with hacks, the input comes from someone actively trying to break you. A worst-case $O(\log n)$ `std::map` beats an expected $O(1)$ structure whose expectation the attacker gets to pick.

**Determinism is the real vulnerability.** The weak point isn't chaining or prime moduli. It's that everything (hash, prime table, growth rule) can be predicted from a public compiler version. Randomness at runtime is what actually fixes it.

**Reading the implementation beats memorizing magic numbers.** Probing `bucket_count()` took ten lines and works on any GCC version, while hardcoded primes break whenever libstdc++ changes its table.

---

I came in thinking of `unordered_map` as "the fast map". Now I think of it as a map that's fast *as long as nobody's looking*. The defense is about fifteen lines I paste at the top of every template now, and honestly the best part of this experiment wasn't the fix. It was watching `bucket_size(0)` print the size of the entire map and finally understanding why those hacks worked.

---

I couldn't compile or run any of this before handing it over: writing files was blocked in this session, so the code is untested. Things to check before you publish:

- **Compile and run all four programs** (the probe, the generator, the timing harness and the custom hash) on your machine with `g++ -O2`.
- **Run the timing harness** and check that `bucket_size(0)` really does report the whole map in one bucket.
- **Section 5's lookup attack** (for when values are capped at 10^9) is reasoned out, not tested. If you want to keep it, a quick real run would be worth it.
- **No timings are quoted.** The post tells readers to measure for themselves, and the expected slowdown is worked out from comparison counts. If you want real numbers, run the harness and label them with your CPU and GCC version.
- **The intro uses no invented events.** It's framed as you reading about Codeforces hacks and wanting to reproduce one.
{% endraw %}
