---
layout: post
title: 190 Pairs and a Lot of Luck - Finding Habits That Actually Go Together
description: How I would use Bernoulli covariance, Benjamini-Hochberg and effective sample size to find daily habits that really go together.
date: 2026-12-28 13:23:19 +0200
categories:
- Projects & Build Logs
tags:
- statistics
- python
- habits
- simulation
- research
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='DfuREOIUDKo' %}

<!-- /autoblogger:video -->

{% raw %}
Picture a habit tracker with 20 habits in it. Every evening you tick some boxes: ran, read, slept eight hours, no phone in bed. After a few weeks you have a nice grid of ones and zeros, and the obvious question is: **which of these habits go together?** Do I read more on the days I run, or does it just feel that way?

I had been looking at almost the same grid from a much less cheerful angle. My multivariate Bernoulli research is about illness risk, where each illness is a yes/no variable and the interesting part is how those variables move together. Then I came across [Life Tracker](https://github.com/iustinian72/life-tracker), a free and private Android app by Iustinian Stefanescu, and it clicked: swap "has illness $i$" for "did habit $i$ today" and the math doesn't change at all.

One thing before we start: **this is a proposal, not a feature of the app.** Life Tracker inspired the idea, but nothing below is in it yet. What follows is how I would build it, with Python code you can point at your own data.

---

## 1. A Habit Is a Coin With Memory

Let $X_i = 1$ if I did habit $i$ on a given day and $X_i = 0$ if I didn't. That is a Bernoulli variable with probability $p_i$, which I estimate as days done divided by total days.

For two habits, the covariance is:

$$\sigma_{ij} = P(X_i = 1, X_j = 1) - p_i p_j$$

The first term is how often both happen on the same day. The second is how often both *would* happen if the habits ignored each other. **So covariance is just "observed together" minus "expected together by luck".**

Here is a made-up example over 90 days:

- I ran on 54 days, so $p_1 = 0.6$.
- I slept well on 45 days, so $p_2 = 0.5$.
- Both happened on 36 days, so $P(\text{both}) = 0.4$.

If the two were unrelated, I'd expect both on $0.6 \cdot 0.5 \cdot 90 = 27$ days. I got 36. The covariance is $0.4 - 0.3 = 0.1$.

Is 0.1 a lot? Hard to say, because the possible range depends on $p_1$ and $p_2$. So I divide by the standard deviations and get the correlation, called $\varphi$ for yes/no data:

$$\varphi_{ij} = \frac{\sigma_{ij}}{\sqrt{p_i(1-p_i) \, p_j(1-p_j)}} = \frac{0.1}{\sqrt{0.24 \cdot 0.25}} \approx 0.41$$

There is a bonus here. For most variables, zero covariance doesn't mean independence. For two yes/no variables it does, because $p_i$, $p_j$ and $\sigma_{ij}$ together determine all four outcomes (both, only first, only second, neither).

With $n$ habits, all of this fits in one $n \times n$ matrix, with $p_i(1 - p_i)$ on the diagonal. The code is tiny:

```python
import math
import numpy as np

def covariance(X):
  days = X.shape[0]
  p = X.mean(axis=0)
  both = (X.T @ X) / days
  return both - np.outer(p, p)
```

`X` has one row per day and one column per habit. The product `X.T @ X` counts, for every pair at once, the days when both were done.

If this were the whole story, the post would end here. Unfortunately, now luck shows up.

---

## 2. 20 Habits, 190 Chances to Fool Yourself

The matrix is symmetric, so the number of distinct pairs is:

$$\binom{20}{2} = \frac{20 \cdot 19}{2} = 190$$

The classic rule says a result is "significant" if it would appear less than 5% of the time by pure chance. That is reasonable for one question. But I'm asking 190 questions at once.

Suppose none of the 20 habits are related. The expected number of pairs that pass the test anyway is:

$$190 \cdot 0.05 = 9.5$$

**So about nine or ten "discoveries" from data that contains nothing.** An app that did this would cheerfully tell you that flossing goes with chess practice, and you would probably invent a reason why it makes sense. Humans are very good at that part.

---

## 3. Filtering With Benjamini-Hochberg

One fix is Bonferroni: divide the threshold by the number of tests, so $0.05 / 190 \approx 0.00026$. It works, but it's brutal. It tries to avoid even a single false link, and throws away many real ones to do it.

For habits I'd accept a softer promise: *of the links I show you, about 5% or fewer should be false on average.* That is the false discovery rate, and the Benjamini-Hochberg procedure (BH) controls it:

1. Sort the $m$ p-values from smallest to largest.
2. Find the largest rank $k$ where $p_{(k)} \le \frac{k}{m} \cdot 0.05$.
3. Keep the first $k$ pairs.

The intuition is quite elementary. If I use a cutoff $t$, unrelated pairs give me at most about $m \cdot t$ false links. If $k$ pairs pass that cutoff, the false fraction is about $\frac{m \cdot t}{k}$. Requiring this to be at most 0.05 gives $t \le \frac{k}{m} \cdot 0.05$, which is exactly the rule above.

```python
def bh(pvals, q=0.05):
  m = len(pvals)
  order = np.argsort(pvals)
  cutoff = 0
  for rank, idx in enumerate(order, start=1):
    if pvals[idx] <= q * rank / m:
      cutoff = rank
  return order[:cutoff]
```

Notice that the loop doesn't stop at the first failure. A p-value can miss its own threshold and still be kept because a later one passes. Adding a `break` there looks like a harmless optimization, but it changes the algorithm.

The fine print: the 5% guarantee is proven for independent tests and for certain kinds of positive dependence. Pairs that share a habit aren't independent, so I treat it as a good filter that still needs checking by simulation, not as a law of nature.

---

## 4. 90 Days Are Not Really 90 Days

This is the part that is easiest to miss. The usual test assumes every day is a fresh coin flip, and real days aren't like that. If I ran yesterday, I'm probably in a running phase. If I was sick yesterday, today is likely empty too.

**Neighbouring days are similar, so each new day brings less than one day of new information.** Two streaky habits can overlap for two weeks by accident, and a naive test counts that as 14 separate confirmations.

To correct this, let $r_i$ be the correlation between habit $i$ today and the same habit yesterday. A simple model says the memory fades geometrically: $r_i$ after one day, $r_i^2$ after two, and so on. For two unrelated habits, the noise in their covariance gets inflated by:

$$1 + 2(a + a^2 + a^3 + \cdots) = \frac{1 + a}{1 - a}, \quad a = r_i r_j$$

That is just a geometric series. So instead of $N$ days, I effectively have:

$$N_{\text{eff}} = N \cdot \frac{1 - r_i r_j}{1 + r_i r_j}$$

If both habits have $r = 0.5$, then $a = 0.25$ and 90 days shrink to $90 \cdot \frac{0.75}{1.25} = 54$. More than a third of the data was an echo.

If only one habit is streaky and the other has no memory, then $a = 0$ and nothing is lost. An accidental overlap needs streaks on both sides.

---

## 5. Putting It Together

For each pair, I compute $\varphi$, shrink the number of days, and use $z = |\varphi| \sqrt{N_{\text{eff}}}$, which behaves roughly like a standard normal value when the habits are unrelated.

```python
def lag1(x):
  c = x - x.mean()
  total = (c * c).sum()
  if total == 0:
    return 0.0
  return float((c[:-1] * c[1:]).sum() / total)

def find_links(X, q=0.05):
  X = np.asarray(X, dtype=float)
  days, n = X.shape
  S = covariance(X)
  r = [lag1(X[:, i]) for i in range(n)]
  pairs = []
  pvals = []
  for i in range(n):
    for j in range(i + 1, n):
      if S[i, i] == 0 or S[j, j] == 0:
        continue
      phi = S[i, j] / math.sqrt(S[i, i] * S[j, j])
      a = max(0.0, r[i] * r[j])
      eff = days * (1 - a) / (1 + a)
      z = abs(phi) * math.sqrt(eff)
      pairs.append((i, j, phi, eff))
      pvals.append(math.erfc(z / math.sqrt(2)))
  links = [pairs[k] + (pvals[k],) for k in bh(pvals, q)]
  return links, pvals
```

Two small decisions are hidden in there:

- **Habits with zero variance are skipped.** If I brushed my teeth on all 90 days, that's great for me and useless for statistics. Something that never changes can't move together with anything.
- **`a` is never negative.** A negative value would give *more* than 90 effective days, and I'd rather not hand out free evidence.

To test it, I want fake data where I know the answer. Each habit below is streaky, and habit 1 copies habit 0 with probability `copy`. Every other link is luck.

```python
def fake_days(days, n, stick, copy, rng):
  X = np.zeros((days, n))
  X[0] = rng.random(n) < 0.5
  for t in range(1, days):
    repeat = rng.random(n) < stick
    fresh = rng.random(n) < 0.5
    X[t] = np.where(repeat, X[t - 1], fresh)
  follow = rng.random(days) < copy
  X[:, 1] = np.where(follow, X[:, 0], X[:, 1])
  return X

rng = np.random.default_rng(7)
X = fake_days(90, 20, 0.5, 0.7, rng)
links, pvals = find_links(X)

print("pairs tested:", len(pvals))
print("p < 0.05:", sum(p < 0.05 for p in pvals))
print("after BH:", len(links))
for i, j, phi, eff, p in links:
  print(f"{i} + {j}: phi={phi:.2f}, effective days={eff:.0f}, p={p:.1e}")
```

Run it with a few different seeds and compare the second and third lines. The gap between them is the pile of fake insights you didn't show to anybody.

For real data, export a CSV with one row per day and one column per habit, load it with `np.loadtxt("habits.csv", delimiter=",", skiprows=1)`, and pass it to `find_links`. Just be careful with missing days: "I didn't log it" is not the same as "I didn't do it", so drop those rows instead of filling them with zeros.

---

## 6. Why About 90 Days

In my simulations with 10 habits, about 90 days of data found **95% of the strong links, but only 53% of the moderate ones**. So the obvious things show up reliably, and the subtler ones are basically a coin flip.

A rough calculation shows why. With 10 habits there are 45 pairs, so the smallest p-value has to get below $0.05 / 45 \approx 0.0011$, which means $z \approx 3.26$. Take a link with $\varphi = 0.3$ and 90 perfectly independent days:

$$z \approx 0.3 \cdot \sqrt{90} \approx 2.85$$

On its own, that link lands a bit below the bar on average, and streaky days push it lower. For $\varphi = 0.5$ I get $z \approx 4.74$, which clears it comfortably.

The square root is what hurts: to detect a link half as strong, you need four times as many days. **So 90 days is a compromise, not a magic number.** Much less and you mostly see noise, much more and nobody waits for the result.

You can measure this yourself by planting a link and counting how often it is found:

```python
def recovery(days, n, copy, runs=500):
  rng = np.random.default_rng(1)
  found = 0
  for _ in range(runs):
    X = fake_days(days, n, 0.5, copy, rng)
    links, _ = find_links(X)
    for link in links:
      if link[0] == 0 and link[1] == 1:
        found += 1
  return found / runs

for days in (30, 60, 90, 180):
  print(days, recovery(days, 10, 0.5), recovery(days, 10, 0.3))
```

This is a minimal setup with a single planted link, so don't expect it to reproduce my percentages exactly. The results depend on how streaky the habits are, how often they're done, and how many real links exist.

It also matters for the wording in an app. "No link found" must never be displayed as "these habits are unrelated". With a 53% detection rate, silence means very little.

---

## 7. What a Link Doesn't Tell You

Suppose running and good sleep survive every filter. There are still at least three explanations:

- Running helps me sleep.
- Sleeping well gives me the energy to run.
- Weekends give me time for both, and neither affects the other.

The covariance matrix can't distinguish between them. It's symmetric, $\sigma_{ij} = \sigma_{ji}$, so it doesn't even have a place to store a direction. **Correlation is not causation, and BH doesn't change that.** It filters out luck, not hidden causes.

Slow trends are another trap. If I get more disciplined over three months, all my habits rise together and look linked. A sensible next step would be comparing weekdays with weekdays, and checking that a link holds in both halves of the data.

So if this ever became a feature, I'd want it to say something like: "In the last 90 days, you slept well on 67% of the days you ran and 25% of the days you didn't. This doesn't show that one causes the other." Those are the numbers from my example in section 1, and I find them much easier to read than $\varphi = 0.41$.

It could also run entirely on the phone. 190 pairs over 90 days is a trivial amount of work, so a private app could stay private.

---

## What I Take From This

The covariance matrix took four lines of code. Everything else in this post exists to stop me from believing it too quickly.

What I like most is that the same math works for something as serious as illness risk and something as ordinary as reading before bed. For now it's a proposal and some Python, but if you already track your habits, you can try it tonight. And if you have fewer than 90 days, keep ticking the boxes.

*Inspired by [Life Tracker](https://github.com/iustinian72/life-tracker), a free and private Android app by Iustinian Stefanescu.*

<!--
Notes for Andrei, delete before publishing:
1. The Python here has NOT been executed. Running it was blocked in this session, so run it once before you publish.
2. I couldn't open the Life Tracker repo. The post only says what you told me about it, so check the CSV export wording against the app.
3. The 95% and 53% figures are yours. Consider adding the phi values you used for "strong" and "moderate".
-->
{% endraw %}
