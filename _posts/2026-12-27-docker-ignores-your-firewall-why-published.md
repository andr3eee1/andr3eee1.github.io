---
layout: post
title: Docker Ignores Your Firewall - Why Published Ports Walk Right Past UFW
description: Follow a packet through iptables NAT and FORWARD to see why a UFW deny rule can't block a published Docker port, and which fixes actually work.
date: 2026-12-27 08:06:16 +0200
categories:
- Homelab
- Linux
tags:
- docker
- ufw
- iptables
- networking
- security
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='_fzmkJwQvRo' %}

<!-- /autoblogger:video -->

{% raw %}
Take a Linux box with UFW enabled, start a container with a published port, then tell the firewall to block that port:

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw enable

docker run -d --name web -p 8080:80 nginx
sudo ufw deny 8080/tcp
```

`ufw status` proudly lists `8080/tcp DENY`. Now run `curl http://<server-ip>:8080` from another machine on the network, and nginx says hello.

The first time I dug into this for my homelab, my instinct was that I had messed up the UFW rule. I hadn't. The rule is correct, it is loaded, and it is completely irrelevant. "Docker disables your firewall" is the popular explanation, but it isn't true either. **UFW is still guarding the door. The packet just never goes through that door.**

In this post I want to follow one packet through the kernel, see exactly where the deny rule gets skipped, and then compare the fixes that work with the ones that only look like they do.

*(I'm assuming Docker's default iptables backend and bridge networking, with `eth0` as the external interface. Rule listings are trimmed, and exact chain names differ a bit between Docker versions.)*

---

## 1. The Two Roads Through Netfilter

UFW is not a firewall by itself. It is a friendly frontend that writes iptables rules, and Docker writes iptables rules too. Both are configuring the same kernel subsystem, netfilter.

When a packet arrives from the network, the simplified path looks like this:

```text
                  +--> INPUT ----> local process (sshd, etc.)
                  |
eth0 --> PREROUTING --> routing decision
                  |
                  +--> FORWARD --> another interface (docker0, etc.)
```

The important part is the fork in the middle. After `PREROUTING`, the kernel looks at the destination IP and asks: is this packet for me, or for somebody else?

- If the destination is one of the host's own addresses, the packet goes to `INPUT`.
- If it is any other address and forwarding is enabled, it goes to `FORWARD`.

**A packet arriving from the network takes one of these roads, never both.** A rule in `INPUT` has no opinion about a packet in `FORWARD`.

So where does `ufw deny 8080/tcp` go?

```bash
sudo iptables -S ufw-user-input
```

```text
-A ufw-user-input -p tcp -m tcp --dport 22 -j ACCEPT
-A ufw-user-input -p tcp -m tcp --dport 8080 -j DROP
```

The chain is called `ufw-user-input`, and it is reached from `INPUT`. That makes sense for `sshd`, which is a normal process on the host. A container isn't one, at least from the network's point of view. It lives in its own network namespace, with its own IP, behind a virtual bridge.

---

## 2. The Packet Changes Its Address

But wait, I'm sending the packet to the server's own IP. Shouldn't the routing decision send it to `INPUT`?

It would, if Docker hadn't rewritten the destination first. Look at the NAT table:

```bash
sudo iptables -t nat -S
```

```text
-A PREROUTING -m addrtype --dst-type LOCAL -j DOCKER
-A DOCKER ! -i docker0 -p tcp -m tcp --dport 8080 -j DNAT --to-destination 172.17.0.2:80
```

In plain English: if a packet is addressed to this host on TCP port 8080, replace its destination with `172.17.0.2:80`, the container's private address.

This is DNAT (Destination NAT), and it happens in `PREROUTING`, **before** the routing decision. Suppose my laptop is `192.168.1.50` and the server is `192.168.1.10`:

| Stage | Source | Destination |
|---|---|---|
| Arrives on `eth0` | `192.168.1.50:51000` | `192.168.1.10:8080` |
| After `PREROUTING` | `192.168.1.50:51000` | `172.17.0.2:80` |
| Routing decision | "not my address" | goes to `FORWARD` |

By the time the kernel picks a road, the packet is no longer addressed to the host. It is off to `FORWARD`, and my deny rule sits in `INPUT` waiting for a packet that never shows up.

There are actually two mismatches here. The packet is in the wrong chain, and it also has the wrong port. Even if I copied the same rule into `FORWARD`, `--dport 8080` wouldn't match, because the destination port is now 80. **This second detail is what breaks a lot of the attempted fixes.**

---

## 3. Who Gets to Speak First in FORWARD

UFW also has rules in `FORWARD`, and its default policy for routed traffic is normally to deny. So why doesn't that catch the packet?

Because iptables evaluates rules in order, and Docker puts its jumps at the top:

```bash
sudo iptables -S FORWARD
```

On a recent Docker version, it looks roughly like this:

```text
-P FORWARD DROP
-A FORWARD -j DOCKER-USER
-A FORWARD -j DOCKER-FORWARD
-A FORWARD -j ufw-before-logging-forward
-A FORWARD -j ufw-before-forward
-A FORWARD -j ufw-after-forward
-A FORWARD -j ufw-after-logging-forward
-A FORWARD -j ufw-reject-forward
-A FORWARD -j ufw-track-forward
```

Somewhere inside Docker's chains there is a rule for my container:

```text
-A DOCKER -d 172.17.0.2/32 ! -i docker0 -o docker0 -p tcp -m tcp --dport 80 -j ACCEPT
```

`ACCEPT` is a terminal verdict for the `filter` table's `FORWARD` chain. The packet is let through and the UFW chains below are never consulted.

This is also why `ufw route deny`, which does write to the forward side, isn't enough by itself: its rules live in a chain that is only reached after Docker has already said yes.

The full trip is:

1. The packet arrives for `192.168.1.10:8080`.
2. `nat/PREROUTING` rewrites it to `172.17.0.2:80`.
3. Routing sends it to `FORWARD`.
4. `DOCKER-USER` runs, and by default does nothing.
5. Docker's own chain accepts it.
6. UFW never gets a vote.

From Docker's perspective this isn't a bug. I wrote `-p 8080:80`, and that means "make this reachable from outside". The surprising part is that `-p 8080:80` is shorthand for `-p 0.0.0.0:8080:80`, so "outside" means every interface.

---

## 4. Prove It With Counters

I don't like trusting diagrams when the kernel can just tell me what happened. Every iptables rule has a packet counter, so I can watch which ones move.

On the server:

```bash
# DNAT rule: should increase for each new connection
sudo iptables -t nat -L DOCKER -n -v

# UFW deny rule: should not move
sudo iptables -L ufw-user-input -n -v
```

Then, from **another machine**, here is a small Python probe:

```python
import socket
import sys


def is_open(host, port, timeout=2.0):
  try:
    with socket.create_connection((host, port), timeout=timeout):
      return True
  except OSError:
    return False


if len(sys.argv) < 3:
  print("usage: probe.py <host> <port> [port ...]")
  sys.exit(1)

host = sys.argv[1]
for arg in sys.argv[2:]:
  port = int(arg)
  state = "closed/filtered"
  if is_open(host, port):
    state = "OPEN"
  print(f"{host}:{port} {state}")
```

```bash
python3 probe.py 192.168.1.10 22 8080
```

Run the probe, list the counters again, and compare. The DNAT counter goes up and the UFW one doesn't.

**Don't test this from the server itself.** Locally generated packets never pass through `PREROUTING`, and connections to `127.0.0.1` are typically handled by Docker's userland proxy. You would be testing a different path from the one an attacker uses.

---

## 5. The Fixes That Actually Work

### Fix A - Don't publish the port

The best firewall rule is the one I don't need. Containers on the same Docker network can already talk to each other, so a database used only by an app doesn't need `ports:` at all:

```yaml
services:
  proxy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro

  app:
    image: my-app:latest

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./db_password.txt
```

The proxy reaches `app` by name, `app` reaches `db` at `db:5432`, and only the proxy has a DNAT rule facing the world.

### Fix B - Bind to a specific address

If I need the port on the host, but not on the network, I bind it to loopback:

```bash
docker run -d --name web -p 127.0.0.1:8080:80 nginx
```

This works nicely with a reverse proxy running directly on the host, or with an SSH tunnel:

```bash
ssh -L 8080:127.0.0.1:8080 user@server
```

One caveat: Docker's documentation warns that before version 28.0.0, machines on the same L2 segment could, in some setups, reach ports published to localhost. If you rely on this, update Docker.

The same trick works with a VPN address, so a service is only published on that interface. The address must exist when the container starts, though.

### Fix C - Filter in `DOCKER-USER`

Sometimes I do want the port published, but only for some clients. Docker provides the `DOCKER-USER` chain for this. It runs before Docker's own accept rules, and Docker leaves your rules in it alone.

This is the tempting version:

```bash
# Looks right, matches nothing
sudo iptables -I DOCKER-USER -i eth0 -p tcp --dport 8080 -j DROP
```

It fails for the reason from section 2: DNAT already changed the port to 80. I could match port 80, but then I'd hit every container that listens on 80 internally. The better option is to ask conntrack for the **original** destination port:

```bash
sudo iptables -I DOCKER-USER -i eth0 -p tcp \
  -m conntrack --ctorigdstport 8080 --ctdir ORIGINAL \
  ! -s 192.168.1.0/24 -j DROP
```

This drops traffic to published port 8080 unless it comes from my LAN. The `--ctdir ORIGINAL` part matters: without it, a rule for port 443 would also match the replies to HTTPS connections my containers open to the internet, because the original destination port of those connections is 443 too. That is a fun one to debug.

The downside is that rules added this way disappear on reboot, so they need to be persisted, for example with a systemd unit.

### Fix D - Plug UFW into `DOCKER-USER`

If I want UFW to stay the single place where I manage rules, I can send Docker's traffic through UFW's forward chain first. This is the idea behind the `ufw-docker` project. A minimal version goes at the end of `/etc/ufw/after.rules`:

```text
*filter
:ufw-user-forward - [0:0]
:DOCKER-USER - [0:0]
-A DOCKER-USER -m conntrack --ctstate RELATED,ESTABLISHED -j RETURN
-A DOCKER-USER -i eth0 -j ufw-user-forward
-A DOCKER-USER -i eth0 -j DROP
COMMIT
```

Reload, then explicitly allow what should be public:

```bash
sudo ufw reload
sudo ufw route allow in on eth0 proto tcp to 172.17.0.2 port 80
```

Now published ports are **denied by default**, which is what I expected from UFW in the first place. There are three things to watch out for:

- The rule uses the container's port (80), not the published one (8080), because of DNAT.
- Container IPs can change when containers are recreated, so assign a static one or match the whole subnet.
- `DOCKER-USER` sees *all* forwarded traffic, not only Docker's. If the machine also routes a VPN or VMs through `eth0`, the final `DROP` affects them too.

Also, loading this block replaces whatever was in `DOCKER-USER`, so don't mix it with manual rules from Fix C.

---

## 6. The Fix That Mostly Breaks Things

Search for this problem and you'll quickly find this suggestion for `/etc/docker/daemon.json`:

```json
{
  "iptables": false
}
```

It does stop Docker from writing its rules. But those rules weren't there just to annoy me. They also provide masquerading, which gives containers outbound internet access, and the isolation between Docker networks. Published ports may still work through the userland proxy, but then the container sees the proxy's address instead of the real client IP, which makes access logs a lot less useful.

**Turning this off means I'm now responsible for writing all of Docker's networking rules by hand.** For a homelab, that's a terrible trade.

Here is how I'd choose between the options:

| Situation | Fix |
|---|---|
| Only other containers need it | A - don't publish |
| Only the host or an SSH tunnel needs it | B - bind to `127.0.0.1` |
| Only certain clients should reach it | C - `DOCKER-USER` |
| I want UFW to control everything | D - UFW integration |
| "Just make Docker stop" | Not `iptables: false` |

And don't forget IPv6. `iptables` only covers IPv4, so if your Docker networks have IPv6 enabled, C and D need equivalents in `ip6tables` and `/etc/ufw/after6.rules`.

---

## 7. Auditing What Is Already Exposed

Before changing anything, I want to know what is currently published:

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

Anything showing `0.0.0.0:` or `[::]:` is listening on every interface. To get just those containers:

```bash
docker ps --format '{{.Names}} {{.Ports}}' | grep -E '0\.0\.0\.0:|\[::\]:'
```

For each line, I ask one question: does something outside this machine really need this? If not, it gets Fix A or B. Then I run the probe again from another machine, because `ufw status` has already shown that it can't answer this for me.

---

## What I Took Away From This

I started out thinking Docker was bypassing the firewall. What really happens is less dramatic: DNAT changes the destination, routing picks `FORWARD` instead of `INPUT`, and Docker's accept rule comes before UFW's chains. Every piece does what it was told.

My default now is boring: don't publish the port, and if I have to, put `127.0.0.1` in front of it. `DOCKER-USER` is for the cases where that isn't enough. **A firewall rule only protects you if the packet actually reaches it**, and the only way I trust that is by checking from the outside.
{% endraw %}
