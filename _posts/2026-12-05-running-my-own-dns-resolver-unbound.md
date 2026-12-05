---
layout: post
title: Running My Own DNS Resolver - Unbound, Pi-hole and What My Network Was Asking For
description: 'A homelab build log: a recursive Unbound resolver behind Pi-hole, then a Python script that digs through the query logs to find devices that phone home.'
date: 2026-12-05 08:06:58 +0200
categories:
- Homelab
- Linux
tags:
- dns
- unbound
- pi-hole
- homelab
- networking
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='yNo0hM7RjMk' %}

<!-- /autoblogger:video -->

{% raw %}
Every device in my house asks somebody a question before it does anything on the internet. The TV, the phones, the printer, my Arch laptop, the cheap smart plug I keep forgetting exists. Each one starts with "what is the IP of this name?" Until recently, all of those questions went straight to my ISP's resolver, and I had no idea what they were.

That bothered me more than it should have. I run a homelab. I have dashboards for CPU temperature on machines that are basically never hot. And yet the most revealing log on my network, the list of every domain every device wants to talk to, was being kept by someone else, and I couldn't read it.

So I fixed that. I set up **Pi-hole** for filtering and logging, and put **Unbound** behind it as a fully recursive resolver, so no single upstream provider sees all my lookups. Then I did the part I actually cared about: I opened the query database and went looking for devices that phone home on a timer.

This post covers the build, the gotchas, and the script I use to read the logs.

---

## 1. What a Recursive Resolver Actually Does

Most people (me included, a while back) treat DNS as a single box: you ask 1.1.1.1, it answers. But 1.1.1.1 is a **forwarding target**. It's a big recursive resolver run by someone else, and it does the real work for you.

Recursion is the work. To resolve `api.example.com` with an empty cache, a resolver:

1. Asks a **root server** "who handles `.com`?" and gets a referral to the `.com` TLD servers.
2. Asks a **`.com` server** "who handles `example.com`?" and gets a referral to that domain's authoritative nameservers.
3. Asks the **authoritative server** for `api.example.com` and finally gets the A/AAAA record.

Unbound does this itself, starting from a built-in list of root server addresses. No Google, no Cloudflare, no ISP resolver involved. Each authoritative server only sees the part of the question it needs, especially with QNAME minimisation turned on, which sends `.com` servers just `example.com` and not the full name.

**To be honest about the privacy gain: recursion spreads your queries across many servers instead of giving them all to one, but it doesn't encrypt them.** Plain DNS to authoritative servers is still UDP on port 53, so my ISP can still sniff it if they want to. What I get is no single logging point that has the complete picture, plus a full log that I own.

The cost is latency on a cold cache. Let $h$ be the cache hit rate, $t_c$ the time to answer from cache, and $t_r$ the time for a full recursive walk. The expected lookup time is:

$$E[T] = h \cdot t_c + (1 - h) \cdot t_r$$

$t_c$ is basically the LAN round trip, under a millisecond. $t_r$ is at least three internet round trips, often more when nameservers need their own resolution. Since home traffic keeps hitting the same few hundred domains, $h$ climbs fast once the cache is warm, so $E[T]$ ends up dominated by the cheap term. You can check this on your own setup with `unbound-control stats_noreset`, which reports `total.num.cachehits` and `total.num.cachemiss`. Don't trust anyone's blog numbers for this, mine included.

---

## 2. Installing Unbound Behind Pi-hole

My setup runs on a small Debian VM in the homelab. Pi-hole doesn't officially support Arch, and I'd rather keep my DNS on something boring. Pi-hole listens on port 53 for the LAN, and Unbound listens only on localhost port 5335.

```bash
sudo apt install unbound
curl -sSL https://install.pi-hole.net | bash
```

(Yes, piping curl into bash. Read the script first. I did, mostly.)

Here's the Unbound config, based on the one in Pi-hole's documentation, with my notes on why each line is there:

```yaml
# /etc/unbound/unbound.conf.d/pi-hole.conf
server:
  verbosity: 0
  interface: 127.0.0.1
  port: 5335
  do-ip4: yes
  do-udp: yes
  do-tcp: yes
  do-ip6: no
  prefer-ip6: no

  # DNSSEC hardening
  harden-glue: yes
  harden-dnssec-stripped: yes
  use-caps-for-id: no

  # avoid IP fragmentation of large UDP answers
  edns-buffer-size: 1232

  # refresh popular entries before they expire
  prefetch: yes
  qname-minimisation: yes

  num-threads: 1
  so-rcvbuf: 1m

  # never let public names resolve to private ranges (DNS rebinding)
  private-address: 192.168.0.0/16
  private-address: 169.254.0.0/16
  private-address: 172.16.0.0/12
  private-address: 10.0.0.0/8
  private-address: fd00::/8
  private-address: fe80::/10
```

Two lines are worth explaining.

**`edns-buffer-size: 1232`** comes from simple arithmetic. IPv6 guarantees every link can carry at least 1280 bytes without fragmenting. Subtract the 40-byte IPv6 header and the 8-byte UDP header:

$$1280 - 40 - 8 = 1232$$

If a DNS answer fits in 1232 bytes, it never gets fragmented, and fragmented UDP is what middleboxes love to drop silently. Anything bigger gets truncated, and the resolver retries over TCP. This value came out of the 2020 "DNS Flag Day" and is now the common default.

**`prefetch: yes`** tells Unbound to refresh a cached record in the background when someone asks for it during the last 10% of its TTL. Popular domains basically never expire from the cache, which pushes $h$ in the formula above even closer to 1.

---

## 3. The Debian Gotcha and Wiring It Together

First thing that broke: on recent Debian releases, the `unbound` package ships a `unbound-resolvconf` service that tries to make Unbound the system resolver and pushes upstream forwarders into its config. That quietly undoes the "fully recursive" part. Pi-hole's docs call this out, and the fix is:

```bash
sudo systemctl disable --now unbound-resolvconf.service
sudo sed -Ei 's/^unbound_conf=/#unbound_conf=/' /etc/resolvconf.conf
sudo rm -f /etc/unbound/unbound.conf.d/resolvconf_resolvers.conf
sudo systemctl restart unbound
```

Then I tested Unbound by itself before touching Pi-hole. The `dnssec.works` test domains are perfect for this: one is signed correctly, and the other is deliberately broken.

```bash
dig dnssec.works @127.0.0.1 -p 5335        # expect NOERROR, "ad" flag set
dig fail01.dnssec.works @127.0.0.1 -p 5335 # expect SERVFAIL
```

**If the broken domain comes back `SERVFAIL`, DNSSEC validation is working.** The resolver refuses to hand out an answer it can't verify. The first `dig` will also feel slow. That's a cold recursive walk. Run it again and it comes straight from cache.

Next, point Pi-hole at Unbound. Pi-hole v6 dropped the old `setupVars.conf` mess for a single TOML config, and you can set values from the CLI:

```bash
sudo pihole-FTL --config dns.upstreams '["127.0.0.1#5335"]'
```

Or in the web UI: Settings → DNS, untick every public provider, and add `127.0.0.1#5335` as a custom upstream. Finally, I set the router's DHCP server to give out the Pi-hole's address as the only DNS server. Don't add a fallback like `8.8.8.8`. Clients will happily use the fallback whenever they feel like it, and your filtering becomes optional.

---

## 4. Catching the Devices That Ignore You

That last point leads to the most interesting problem. **Some devices don't care what DHCP tells them.** Certain streaming sticks, smart TVs and IoT gadgets hardcode a public resolver and go straight to it. Pi-hole never sees those queries.

My router runs Linux with nftables, so I can catch them with a DNAT rule that redirects any port-53 traffic not going to the Pi-hole (here `192.168.1.2`):

```bash
table ip dnsredirect {
  chain prerouting {
    type nat hook prerouting priority dstnat; policy accept;
    iifname "br-lan" ip saddr != 192.168.1.2 ip daddr != 192.168.1.2 udp dport 53 dnat to 192.168.1.2
    iifname "br-lan" ip saddr != 192.168.1.2 ip daddr != 192.168.1.2 tcp dport 53 dnat to 192.168.1.2
  }
  chain postrouting {
    type nat hook postrouting priority srcnat; policy accept;
    oifname "br-lan" ip daddr 192.168.1.2 udp dport 53 masquerade
    oifname "br-lan" ip daddr 192.168.1.2 tcp dport 53 masquerade
  }
}
```

My first version didn't have the `postrouting` chain, and redirected lookups just timed out. The reason: the client sends a query to `8.8.8.8`, the router rewrites the destination to the Pi-hole, and the Pi-hole, being on the same LAN, replies **directly** to the client with source address `192.168.1.2`. The client was waiting for an answer from `8.8.8.8`, so it drops the packet. The masquerade forces the reply back through the router, which undoes the translation.

The trade-off turned out to be useful. Redirected queries now show up in Pi-hole as coming **from the router's IP**. Normal clients talk to the Pi-hole directly on the same subnet and never touch the router's NAT. So any traffic logged from the router is, by construction, from a device that tried to bypass my DNS. That's a free "who's misbehaving" signal. To work out exactly which device it was, I briefly run `tcpdump -i br-lan port 53 and not host 192.168.1.2` on the router.

Browsers are the other bypass route, via DNS-over-HTTPS. Firefox checks the canary domain `use-application-dns.net` before turning DoH on by default, and Pi-hole answers that domain with NXDOMAIN out of the box, which tells Firefox to stay on the system resolver. Hardcoded DoH inside apps is a harder problem, and I haven't solved it.

---

## 5. Reading the Query Log Like a Dataset

This is the part I built the whole thing for. Pi-hole's FTL engine keeps every query in a SQLite database at `/etc/pihole/pihole-FTL.db`, and the `queries` view has the columns I need: `timestamp`, `client`, `domain`, `status`.

The web UI is fine for "top domains", but I wanted to answer a sharper question: **which client-domain pairs repeat on a fixed schedule?** A human browsing produces irregular bursts. A device checking in with its vendor every few minutes produces clockwork.

The tool for spotting clockwork is very simple. For each (client, domain) pair, sort the timestamps $t_1 < t_2 < \dots < t_n$ and compute the gaps:

$$\Delta_i = t_{i+1} - t_i$$

Then take the coefficient of variation of those gaps:

$$CV = \frac{\sigma_\Delta}{\mu_\Delta}$$

If a device queries every 300 seconds, every $\Delta_i \approx 300$, so $\sigma_\Delta$ is tiny and $CV \to 0$. Random human activity gives $CV$ around 1 or higher (for completely random, Poisson-like arrivals, the gaps are exponential and $CV = 1$ exactly). **A low CV over many samples is a strong sign of a timer.**

Two practical problems showed up right away:

- **A and AAAA come in pairs.** Many clients ask for both record types at the same moment, which creates gaps of ~0 seconds and wrecks the statistics. I merge queries less than 2 seconds apart into one "event".
- **TTL shapes everything.** A well-behaved client caches the answer for the record's TTL, so the interval Pi-hole sees is roughly $\max(\text{timer}, \text{TTL})$, not the device's real check-in interval. A 60-second TTL on a vendor domain can make a polite device look aggressive. This was the most important thing I learned about reading these logs.

Here's the script:

```python
#!/usr/bin/env python3
import sqlite3
import statistics
import sys
import time
from collections import defaultdict

DB = "/etc/pihole/pihole-FTL.db"
BLOCKED = {1, 4, 5, 6, 7, 8, 9, 10, 11}
MERGE_WINDOW = 2.0
MIN_EVENTS = 20


def load(days):
  since = time.time() - days * 86400
  con = sqlite3.connect(f"file:{DB}?mode=ro", uri=True)
  rows = con.execute(
    "SELECT timestamp, client, domain, status FROM queries "
    "WHERE timestamp >= ? ORDER BY timestamp",
    (since,),
  ).fetchall()
  con.close()
  return rows


def merge_bursts(times):
  events = []
  for t in times:
    if not events or t - events[-1] > MERGE_WINDOW:
      events.append(t)
  return events


def periodicity(events):
  gaps = [b - a for a, b in zip(events, events[1:])]
  mu = statistics.mean(gaps)
  if mu == 0:
    return None
  sigma = statistics.pstdev(gaps)
  return statistics.median(gaps), sigma / mu


def main():
  days = float(sys.argv[1]) if len(sys.argv) > 1 else 1.0
  pairs = defaultdict(list)
  blocked = defaultdict(int)

  for ts, client, domain, status in load(days):
    pairs[(client, domain)].append(ts)
    if status in BLOCKED:
      blocked[(client, domain)] += 1

  report = []
  for key, times in pairs.items():
    events = merge_bursts(times)
    if len(events) < MIN_EVENTS:
      continue
    result = periodicity(events)
    if result is None:
      continue
    median_gap, cv = result
    per_day = len(events) / days
    report.append((cv, per_day, median_gap, blocked[key], key))

  report.sort(key=lambda r: (r[0], -r[1]))
  print(f"{'CV':>5} {'ev/day':>8} {'gap(s)':>8} {'blk':>6}  client  domain")
  for cv, per_day, gap, blk, (client, domain) in report[:30]:
    print(f"{cv:5.2f} {per_day:8.0f} {gap:8.0f} {blk:6d}  {client}  {domain}")


if __name__ == "__main__":
  main()
```

I run it with `sudo python3 dnsclock.py 7` for a week of data. The database is opened read-only (`mode=ro`), so it can't interfere with FTL writing to it. Sorting by CV first puts the most clockwork-like pairs at the top, and `ev/day` shows which of them are actually loud.

---

## 6. How I Read the Output

I'm not going to paste my own table: it's full of device IPs and vendor hostnames from my network, and the exact numbers only mean something for my house anyway. Here are the patterns the script makes easy to spot, so you know what to look for in yours:

- **Telemetry and analytics endpoints** with low CV and high events per day. Pi-hole is already blocking many of them (the `blk` column). Blocked ones are usually *louder*: when the device gets NXDOMAIN or `0.0.0.0`, it often retries on a short backoff instead of waiting out a TTL. Blocking can make a device query *more* often, which surprised me at first.
- **Connectivity checks.** Phones and laptops regularly fetch a known URL to detect captive portals. These are harmless, but they show up as near-perfect timers, and you should know what they are before panicking.
- **NTP and time servers**, also periodic, also harmless.
- **Firmware and update checks** with long gaps (hours) and low CV. These are the ones I actually think about: they tell me which devices still get updates and which vendor they trust.
- **Anything from the router's IP**, which (as explained in section 4) means a device with hardcoded DNS.

To turn a `gap(s)` value into a real check-in interval, compare it against the TTL. Run `dig +noall +answer some.vendor.domain` and look at the second column. If the median gap roughly equals the TTL, the device is just respecting the cache, and its real timer may be much shorter. If the gap is much *larger* than the TTL, you're seeing the device's own schedule.

When something looks bad, I resist adding it to the denylist right away. I've broken a device by blocking the domain it uses to check whether the internet works, after which it decided it was offline and stopped doing its actual job. Now I use Pi-hole's group management to block for one client first and watch what happens.

---

## Takeaway

What I value most here isn't the ad-blocking, though that's a nice bonus. It's that **the most honest description of what my devices do now lives on a machine I control, in a SQLite file I can query.** Unbound took more care than I expected (the resolvconf trap, the 1232-byte detail), and the DNAT redirect taught me more about NAT reply paths than any networking class.

The thing I'd tell anyone starting this: don't trust the dashboard's "top domains" list alone. Query counts are shaped by TTLs, retries and blocking itself. Fifteen lines of statistics on raw timestamps tell you much more than a bar chart. And DNS is only the question a device asks, not proof of what it sends afterwards. For that, the next project is clearly flow logs.
{% endraw %}
