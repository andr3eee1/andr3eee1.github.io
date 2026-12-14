---
layout: post
title: Time-Travel Debugging with rr - Recording a Crash Once and Replaying It Backwards
description: How I use rr to record a flaky multithreaded C crash once, then run it backwards with reverse-continue and watchpoints to find the write that broke memory.
date: 2026-12-14 08:06:47 +0200
categories:
- Tools & Workflow
- Debugging
tags:
- rr
- gdb
- c
- debugging
- linux
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='gHYu1rCiZUw' %}

<!-- /autoblogger:video -->

{% raw %}
Every C programmer eventually meets this bug: the program crashes once in twenty runs. You attach GDB and it runs fine. You add a `printf` and the crash disappears, because the extra I/O changed the timing. When it does finally segfault, the backtrace points at a line that is completely innocent. That line only *read* a corrupted pointer. Something else, much earlier and in a different thread, *wrote* the garbage.

A normal debugger is the wrong tool here. It only lets you move forward, but the answer is in the past. You need to stand at the crash and ask, "who last touched this memory?", and then jump straight to that moment.

That is what **rr** does. It's a record-and-replay debugger from Mozilla. You record the program once, and every replay of that recording is identical down to the instruction, including the thread interleaving that caused the crash. On top of that recording, GDB gets `reverse-continue`, `reverse-step` and reverse watchpoints. In this post I build a small multithreaded C program with a nasty race, catch the crash with rr, and walk backwards from the segfault to the exact write that corrupted memory.

---

## 1. Why Normal Debugging Fails on Nondeterministic Bugs

Two things make a bug nondeterministic: **thread scheduling** and **inputs from the outside world** (syscall results, signals, timing, `rdtsc`, ASLR addresses). Change any of them and you may get a different execution.

GDB with breakpoints changes them a lot. Stopping a thread at a breakpoint gives the other threads time to run ahead, so the interleaving that caused the crash simply doesn't happen. It's the observer effect, in a debugger.

rr's approach is to make the execution deterministic after the fact:

- During **recording**, it saves every source of nondeterminism to a trace: syscall results, signal delivery points, and the exact moments where the scheduler switched threads.
- During **replay**, it feeds those saved values back. The program never actually talks to the kernel. It gets the recorded answers instead.

The clever part is how rr knows *where* a context switch happened. Instruction addresses aren't enough, because a loop runs the same address thousands of times. rr uses the CPU's hardware performance counters to count **retired conditional branches**. A position in the program becomes the pair (instruction pointer, branches retired so far), and that pair is unique. In replay, rr programs the counter to interrupt just before the target count and then single-steps to the exact instruction.

There is one consequence you have to know up front: **rr runs all threads of the recorded process on a single core**, one at a time. It can't record true parallel memory races at instruction granularity, so it serializes them. The race still exists, but now it only shows up when rr preempts a thread at the wrong moment. Section 4 covers how to make that more likely.

---

## 2. Setting Up rr

rr needs a few things from the system:

1. **An x86-64 CPU (Intel or AMD Zen) or a recent AArch64 CPU** with working performance counters. Many cloud VMs don't expose the PMU to guests, and then rr refuses to start. On bare metal you're usually fine.
2. **Permission to use perf events.** Most distros ship with `perf_event_paranoid` set too high for rr.
3. On **AMD Zen**, a workaround for a hardware quirk with the branch counter. The rr repo ships a script for it (`scripts/zen_workaround.py`). rr's error message tells you if you need it.

On Arch, rr is in the AUR. After installing it:

```bash
# check the current value; rr wants 1 or lower
cat /proc/sys/kernel/perf_event_paranoid

# temporary, until reboot
sudo sysctl kernel.perf_event_paranoid=1

# permanent
echo 'kernel.perf_event_paranoid = 1' | sudo tee /etc/sysctl.d/10-rr.conf
```

A quick sanity check that recording works at all:

```bash
rr record /bin/true
rr replay -a   # -a: replay to the end without stopping in gdb
```

If those two commands work, the hard part of setup is over.

---

## 3. A Program That Crashes Sometimes

I wanted a bug that behaves like a real one: the crash and the cause sit in different threads, at different times, in different functions. Here's the program:

```c
#include <pthread.h>
#include <stdio.h>

#define SLOTS 16
#define ITERS 200000

struct table {
  int slots[SLOTS];
  int *owner;
};

static struct table t;
static int count = 0;
static int sink = 42;

static void *producer(void *arg) {
  int id = (int)(long)arg;
  for (int i = 0; i < ITERS; i++) {
    if (count < SLOTS) {
      t.slots[count] = id;
      count++;
    }
    if (count >= SLOTS) {
      count = 0;
    }
  }
  return NULL;
}

int main(void) {
  pthread_t a, b;
  t.owner = &sink;
  pthread_create(&a, NULL, producer, (void *)1L);
  pthread_create(&b, NULL, producer, (void *)2L);
  pthread_join(a, NULL);
  pthread_join(b, NULL);
  printf("owner says %d\n", *t.owner);
  return 0;
}
```

The bug is a textbook **check-then-act race** on `count`, which isn't protected by anything. Here's one interleaving that breaks it:

1. Thread A reads `count == 15` and passes the `count < SLOTS` check.
2. A gets preempted. Thread B runs, also sees 15, writes `slots[15]`, and increments `count` to 16.
3. Before B can reset `count` to 0, A resumes. A has already passed the check, so it reloads `count` and writes `t.slots[16] = 1`.

`slots` has 16 elements, so `slots[16]` is one past the end. In this struct, one past the end is exactly where `owner` starts. On x86-64, `slots` is $16 \times 4 = 64$ bytes and `owner` is an 8-byte pointer at offset 64, so the stray `int` write replaces the **low 4 bytes** of the pointer (little-endian). A pointer like `0x555555558010` becomes something like `0x555500000001`. That address isn't mapped.

Nothing happens at the moment of corruption. The program keeps running for thousands more iterations. The crash only comes later in `main`, at `*t.owner`, which is far from the code that caused it.

Compile it without optimizations and with debug info:

```bash
gcc -O0 -g -pthread race.c -o race
```

**`-O0` matters here.** At `-O2` the compiler may keep `count` in a register for the whole loop (it's allowed to, since a data race is undefined behavior). That can make the race disappear or change shape completely. That's a reminder that UB bugs are slippery even before you bring in a debugger.

---

## 4. Recording Until It Crashes

Running `./race` directly on a multicore machine crashes now and then. Under rr, though, the threads run one at a time, so the race window is only hit when rr's scheduler preempts A in the few instructions between the check and the write. The default scheduler uses fairly long time slices, so that rarely lines up.

That's what **chaos mode** is for. `rr record --chaos` randomizes thread priorities and time-slice lengths, so rare interleavings come up much more often. It was designed for exactly this kind of hunting.

Here's a rough way to think about the odds, with illustrative numbers rather than measured ones. Say each preemption has a probability $p$ of landing inside the bad window while the other thread is in the matching state. Over $N$ preemptions in one run, the chance of seeing the crash at least once is

$$P(\text{crash}) = 1 - (1 - p)^N$$

Chaos mode raises both $p$ (it uses very short slices sometimes) and $N$ (more switches per run). Even with a tiny $p$, a large enough $N$ pushes this toward 1. In practice that means you loop:

```bash
for i in $(seq 1 100); do
  if ! rr record --chaos ./race > /dev/null; then
    echo "crashed on recording $i"
    break
  fi
done
```

`rr record` exits with a failure status when the recorded program dies from a signal, so the loop stops on the first crashing trace. How many tries it takes depends on your CPU and kernel. On a fast run it can be a handful, on an unlucky one it can be dozens. **Once it crashes once, you never have to reproduce it again.** The trace is saved under `~/.local/share/rr/`, and `latest-trace` points to the newest one.

Traces of failed attempts pile up in the same directory, so clean them out once you're done. They're not huge for a toy like this, but a recorded browser can easily take gigabytes.

---

## 5. Replaying to the Crash

```bash
rr replay
```

This drops you into a GDB session connected to rr's replay server. The program is stopped at the very beginning of execution. Just continue:

```text
(rr) continue
Continuing.
[New Thread ...]
[New Thread ...]

Thread 1 received signal SIGSEGV, Segmentation fault.
0x000055555555525e in main () at race.c:37
37        printf("owner says %d\n", *t.owner);
```

Here's what makes rr different: **you can run this command again tomorrow and it crashes in exactly the same place**, with the same thread interleaving and the same addresses. The heisenbug is now completely reproducible.

Let's look at the evidence:

```text
(rr) print t.owner
$1 = (int *) 0x555500000001
(rr) print &sink
$2 = (int *) 0x555555558010 <sink>
```

The top half of the pointer is still correct. The bottom half has been replaced with `1`, which happens to be thread A's `id`. That's a strong hint, but a hint isn't proof. In a real codebase with fifty writers you'd start guessing here, and I don't want to guess.

---

## 6. Going Backwards: Watchpoints in Reverse

This is the core trick. A **watchpoint** stops execution whenever a memory location changes. Normally that's only useful if you set it *before* the bug happens, and with a heisenbug you don't know when that is. In rr you set it **after** the crash and run backwards:

```text
(rr) watch -l t.owner
Hardware watchpoint 1: -location t.owner
(rr) reverse-continue
Continuing.

Thread 2 hit Hardware watchpoint 1: -location t.owner

Old value = (int *) 0x555500000001
New value = (int *) 0x555555558010 <sink>
0x00005555555551c4 in producer (arg=0x1) at race.c:20
20            t.slots[count] = id;
```

`-l` (`-location`) tells GDB to watch the **address** of `t.owner` and not re-evaluate the expression, which is what you want once you're hunting through other threads' frames.

Pay attention to the "Old" and "New" labels: they're **relative to the direction of execution**. Going backwards, "old" is the corrupted value after the write and "new" is the healthy value before it. It's confusing the first time, but it's consistent.

We're now stopped at the exact instruction that corrupted the pointer, in thread A (`arg=0x1`), at line 20. The struct field `owner` was never mentioned in this code. The write landed there because the index went out of bounds:

```text
(rr) print count
$3 = 16
(rr) print id
$4 = 1
```

**`count` is 16 inside a block that only runs if `count < 16`.** So someone changed `count` between the check and the write. Same move again: watch `count` and go back further.

```text
(rr) watch -l count
Hardware watchpoint 2: -location count
(rr) reverse-continue

Thread 3 hit Hardware watchpoint 2: -location count

Old value = 16
New value = 15
0x0000555555555207 in producer (arg=0x2) at race.c:21
21            count++;
```

There's the other half of the race: thread B (`arg=0x2`) incrementing `count` from 15 to 16 while thread A was paused between line 19 and line 20. Running `info threads` here shows thread A parked right after its `count < SLOTS` check. That's the full causal chain, reconstructed from a crash without a single `printf`, and without rerunning the program hoping to get lucky.

---

## 7. The Rest of the Toolbox

Reverse watchpoints do most of the work, but a few other commands are worth knowing:

- **`reverse-next` / `reverse-step`**: step backwards one line, over or into calls.
- **`reverse-finish`**: run backwards to the point where the current function was called. Very handy when you're deep inside a library function and want to see who called it with bad arguments.
- **`reverse-stepi`**: one machine instruction backwards, for when the bug is in inline assembly or the compiler did something surprising.
- **`when`**: prints rr's current event number, a timestamp in the recording. Write it down before exploring so you can come back to it.
- **`checkpoint` / `restart`**: save a point in the replay and jump back to it instantly.
- **`run`**: restarts the replay from the beginning. It doesn't re-execute anything real, so it's fast and it's always the same execution.

You can also jump straight to a known event without the GDB prompt:

```bash
rr replay -g 12345   # start the debugger at event 12345
rr replay -p 4321    # attach the debugger when process 4321 execs
```

`-p` matters for programs that fork, like a shell script that runs your binary three levels deep. Record the whole thing with `rr record ./run_tests.sh` and then attach to the one process that crashed.

---

## 8. Limitations I Ran Into

rr isn't magic, and it's worth knowing where it falls short:

- **Single-core execution.** Recording a heavily parallel program is noticeably slower than running it natively, and some races that need *true* parallelism (two cores writing the same cache line at the same moment) may never show up. Chaos mode helps with scheduling races, not with memory-model weirdness.
- **Hardware and VMs.** No working PMU, no rr. That rules out a lot of CI runners and cloud machines.
- **Shared memory with outside processes.** If another, unrecorded process writes into memory your program shares, rr can't see those writes, and replay may diverge.
- **GPU drivers and some exotic ioctls** aren't supported, so graphics-heavy programs are hit or miss.

For the kind of bug in this post, a crashy multithreaded C or C++ program on a Linux box, none of these got in the way.

---

## Takeaway

What changed for me isn't really the reverse commands. It's the workflow. Before rr, debugging a heisenbug meant guessing, adding logging, rerunning, and hoping. With rr it becomes: **record until it fails once, then treat that failure as a fixed object you can inspect from any angle and at any point in time.** A watchpoint plus `reverse-continue` answers "who wrote this?" exactly, and asking that two or three times in a row usually leads straight to the root cause.

The fix for this program is boring, of course: protect `count` with a mutex, or claim slots with an atomic `fetch_add` and check the returned index. Fixing it was never the hard part. Finding the write was, and rr turns that into a few commands.
{% endraw %}
