---
layout: post
title: Building a Terminal Roguelike in C with Nothing but ncurses - Rooms, Shadows and Ticks
description: A build log of a small C dungeon crawler using only ncurses, covering procedural rooms, recursive shadowcasting FOV and a fixed-timestep game loop.
date: 2026-12-02 08:07:19 +0200
categories:
- Projects & Build Logs
- C
tags:
- c
- ncurses
- roguelike
- gamedev
- algorithms
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='cubWe_EZH4k' %}

<!-- /autoblogger:video -->

{% raw %}
My homelab box has no monitor, no desktop environment and no GPU worth mentioning. The only way I talk to it is SSH. One evening, while staring at a `htop` window over SSH, I wondered whether I could build an actual game that runs in that same terminal. I didn't want a web view, SDL or any engine. Just C, a terminal and `ncurses`.

The obvious genre was a roguelike. They have lived in terminals since the 80s, and an `@` walking around a grid of `#` and `.` is about as minimal as graphics get. I expected it to be a weekend toy. It turned into a good lesson in three things I had never implemented myself: **procedural map generation**, **field-of-view with shadowcasting**, and, unexpectedly, **why a turn-based game still needs a proper fixed-timestep loop**.

This post is the build log. All the code is plain C99 and compiles with:

```bash
gcc -O2 -Wall -Wextra -o crawl crawl.c -lncurses
```

---

## 1. Setting Up ncurses Without Shooting Yourself in the Foot

`ncurses` gives you a virtual screen buffer. You draw characters into it, call `refresh()`, and it works out the smallest set of escape sequences to send to the terminal. That diffing is the whole reason it feels fast even over a laggy SSH connection.

Getting the init sequence right took more trial and error than I'd like to admit:

```c
static void init_terminal(void) {
  initscr();
  cbreak();
  noecho();
  keypad(stdscr, TRUE);
  nodelay(stdscr, TRUE);
  curs_set(0);
  set_escdelay(25);
  start_color();
  init_pair(1, COLOR_WHITE, COLOR_BLACK);
  init_pair(2, COLOR_BLUE, COLOR_BLACK);
  init_pair(3, COLOR_YELLOW, COLOR_BLACK);
}
```

Two lines in there each cost me some debugging:

- **`set_escdelay(25)`**: arrow keys arrive as escape sequences (`ESC [ A`). To tell a lone `ESC` apart from the start of a sequence, ncurses waits for a while after every `ESC`, and the default wait is long enough that pressing Escape to close a menu felt broken. Lowering it fixed that.
- **`nodelay(stdscr, TRUE)`**: this makes `getch()` return `ERR` right away instead of blocking. It matters a lot in section 4.

The other classic mistake is calling `clear()` every frame. `clear()` makes ncurses repaint the whole terminal on the next refresh, and you get flicker. `erase()` only blanks the buffer and lets the diffing do its job.

---

## 2. Procedural Rooms: Rejection Sampling and L-Shaped Corridors

The map is a fixed grid. I used raw static arrays, because the size is known at compile time and I didn't want a single `malloc` in the hot path:

```c
#include <stdint.h>
#include <string.h>

#define MAP_W 80
#define MAP_H 22
#define MAX_ROOMS 12

enum { WALL = 0, FLOOR = 1 };

typedef struct {
  int x, y, w, h;
} Room;

static unsigned char tiles[MAP_H][MAP_W];
static Room rooms[MAX_ROOMS];
static int room_count = 0;
```

Randomness comes from my own xorshift32 instead of `rand()`. That way **a seed fully determines the dungeon on every machine and every libc**, which makes it easy to reproduce a bug: print the seed, rerun with it, and you get the exact same layout.

```c
static uint32_t map_rng = 2463534242u;

static uint32_t rng_next(uint32_t *s) {
  uint32_t x = *s;
  x ^= x << 13;
  x ^= x >> 17;
  x ^= x << 5;
  *s = x;
  return x;
}

static int rng_range(uint32_t *s, int lo, int hi) {
  return lo + (int)(rng_next(s) % (uint32_t)(hi - lo + 1));
}
```

The generator is the simplest one that works. It throws a random rectangle at the map, rejects it if it overlaps an existing room, and otherwise carves it out and connects it to the previous room. That's rejection sampling: no clever packing, just "try 200 times and keep what fits."

The overlap test leaves a gap. A room covers columns $x$ to $x + w - 1$, so two rooms on the same rows are properly separated only when $a_x + a_w < b_x$. That leaves at least one wall column between them:

```c
static int rooms_too_close(const Room *a, const Room *b) {
  return a->x <= b->x + b->w && b->x <= a->x + a->w &&
         a->y <= b->y + b->h && b->y <= a->y + a->h;
}

static void carve_room(const Room *r) {
  for (int y = r->y; y < r->y + r->h; y++) {
    for (int x = r->x; x < r->x + r->w; x++) {
      tiles[y][x] = FLOOR;
    }
  }
}

static void h_tunnel(int x1, int x2, int y) {
  int lo = x1 < x2 ? x1 : x2;
  int hi = x1 < x2 ? x2 : x1;
  for (int x = lo; x <= hi; x++) {
    tiles[y][x] = FLOOR;
  }
}

static void v_tunnel(int y1, int y2, int x) {
  int lo = y1 < y2 ? y1 : y2;
  int hi = y1 < y2 ? y2 : y1;
  for (int y = lo; y <= hi; y++) {
    tiles[y][x] = FLOOR;
  }
}
```

Corridors are L-shaped: go horizontally, then vertically, or the other way around, decided by a coin flip. Without the coin flip every corridor bends the same way and the dungeon looks oddly combed.

```c
static void connect_rooms(const Room *a, const Room *b) {
  int ax = a->x + a->w / 2;
  int ay = a->y + a->h / 2;
  int bx = b->x + b->w / 2;
  int by = b->y + b->h / 2;
  if (rng_next(&map_rng) & 1) {
    h_tunnel(ax, bx, ay);
    v_tunnel(ay, by, bx);
  } else {
    v_tunnel(ay, by, ax);
    h_tunnel(ax, bx, by);
  }
}

static void generate_map(void) {
  memset(tiles, WALL, sizeof(tiles));
  room_count = 0;
  for (int attempt = 0; attempt < 200 && room_count < MAX_ROOMS; attempt++) {
    Room r;
    r.w = rng_range(&map_rng, 4, 12);
    r.h = rng_range(&map_rng, 3, 6);
    r.x = rng_range(&map_rng, 1, MAP_W - r.w - 2);
    r.y = rng_range(&map_rng, 1, MAP_H - r.h - 2);
    int ok = 1;
    for (int i = 0; i < room_count; i++) {
      if (rooms_too_close(&r, &rooms[i])) {
        ok = 0;
        break;
      }
    }
    if (!ok) {
      continue;
    }
    carve_room(&r);
    if (room_count > 0) {
      connect_rooms(&rooms[room_count - 1], &r);
    }
    rooms[room_count++] = r;
  }
}
```

Connecting each room to the previous one guarantees connectivity by construction. The rooms form a chain, so every room is reachable from room 0, and I never had to run a flood fill to check. The downside is that the layout is a bit linear. Corridors often cut through other rooms by accident, though, and those accidental loops make the map feel less like a straight path than it is.

The clamping on `r.x` and `r.y` keeps the outer ring of the map as solid wall. That pays off in the FOV code, where I never have to worry about light leaking off the edge of the array.

---

## 3. Field of View: Recursive Shadowcasting

A roguelike without fog of war is just a maze with the answers printed on it. You need to know which tiles the player can see right now, and which tiles they have seen before (drawn dimmed).

My first idea was raycasting: fire a Bresenham line from the player to every tile within radius $r$ and stop when it hits a wall. That works, but there are about $\pi r^2$ target tiles and each ray walks up to $r$ steps, so the cost is $O(r^3)$. It also gives ugly artifacts, like pillars that cast asymmetric shadows.

**Recursive shadowcasting looks at each tile in the radius roughly once, so it costs $O(r^2)$, and its shadows look right.** The idea is to split the view around the player into 8 octants (45° wedges). Each octant is handled the same way, with a coordinate transform mapping it onto a single canonical one.

In the canonical octant you scan row by row moving away from the player. Row $j$ sits at $dy = -j$, and within it you scan $dx$ from $-j$ to $0$. Every cell covers an angular range, described by the slopes through its corners:

$$
\text{left} = \frac{dx - 0.5}{dy + 0.5}, \qquad \text{right} = \frac{dx + 0.5}{dy - 0.5}
$$

You keep a visible wedge $[\text{end}, \text{start}]$, which starts as the full octant $[0, 1]$. When the scan runs into a wall, the part of the wedge before the wall is still open, so you **recurse** into the next row with that narrower wedge. Then you skip across the wall and continue with a new `start` after it. When the wedge closes completely, the octant is done.

```c
#define FOV_RADIUS 8

static unsigned char visible[MAP_H][MAP_W];
static unsigned char seen[MAP_H][MAP_W];

static const int mult[4][8] = {
  { 1,  0,  0, -1, -1,  0,  0,  1 },
  { 0,  1, -1,  0,  0, -1,  1,  0 },
  { 0,  1,  1,  0,  0, -1, -1,  0 },
  { 1,  0,  0,  1, -1,  0,  0, -1 }
};

static int is_opaque(int x, int y) {
  if (x < 0 || y < 0 || x >= MAP_W || y >= MAP_H) {
    return 1;
  }
  return tiles[y][x] == WALL;
}

static void cast_light(int cx, int cy, int row, double start, double end,
                       int radius, int xx, int xy, int yx, int yy) {
  if (start < end) {
    return;
  }
  double new_start = 0.0;
  for (int j = row; j <= radius; j++) {
    int blocked = 0;
    int dy = -j;
    for (int dx = -j; dx <= 0; dx++) {
      int x = cx + dx * xx + dy * xy;
      int y = cy + dx * yx + dy * yy;
      double l_slope = (dx - 0.5) / (dy + 0.5);
      double r_slope = (dx + 0.5) / (dy - 0.5);
      if (start < r_slope) {
        continue;
      }
      if (end > l_slope) {
        break;
      }
      if (dx * dx + dy * dy <= radius * radius &&
          x >= 0 && y >= 0 && x < MAP_W && y < MAP_H) {
        visible[y][x] = 1;
        seen[y][x] = 1;
      }
      if (blocked) {
        if (is_opaque(x, y)) {
          new_start = r_slope;
          continue;
        }
        blocked = 0;
        start = new_start;
      } else if (is_opaque(x, y) && j < radius) {
        blocked = 1;
        cast_light(cx, cy, j + 1, start, l_slope, radius, xx, xy, yx, yy);
        new_start = r_slope;
      }
    }
    if (blocked) {
      break;
    }
  }
}

static void compute_fov(int px, int py) {
  memset(visible, 0, sizeof(visible));
  visible[py][px] = 1;
  seen[py][px] = 1;
  for (int oct = 0; oct < 8; oct++) {
    cast_light(px, py, 1, 1.0, 0.0, FOV_RADIUS,
               mult[0][oct], mult[1][oct], mult[2][oct], mult[3][oct]);
  }
}
```

The `mult` table is the useful trick. Each column is a 2×2 matrix that rotates or reflects the canonical octant into one of the eight real ones. That's one function and eight matrices, instead of eight copy-pasted loops with the signs flipped.

The check $dx^2 + dy^2 \le r^2$ makes the view a circle instead of a square. Without it the corners of the view are visibly further away than straight ahead, which looks wrong once you notice it.

The bug that took me longest: I had swapped the order of the two early-exit checks (`continue` on `start < r_slope`, `break` on `end > l_slope`). The result *almost* worked. Light went through walls only at certain diagonal angles, so it showed up as a rare glitch rather than an obvious failure. I found it by placing a single pillar in an empty room and walking in circles around it.

Rendering then uses three states per tile: never seen (blank), seen before (dim blue), visible now (white):

```c
static void render_map(void) {
  for (int y = 0; y < MAP_H; y++) {
    for (int x = 0; x < MAP_W; x++) {
      if (!seen[y][x]) {
        continue;
      }
      chtype ch = tiles[y][x] == WALL ? '#' : '.';
      if (visible[y][x]) {
        mvaddch(y, x, ch | COLOR_PAIR(1));
      } else {
        mvaddch(y, x, ch | COLOR_PAIR(2) | A_DIM);
      }
    }
  }
}
```

---

## 4. Why a Turn-Based Game Needs a Fixed Timestep

This is the part I got wrong first.

In a turn-based game nothing happens until you press a key. So the obvious loop is: block on `getch()`, update, render, repeat. It uses 0% CPU and the code is tiny.

Then I wanted *feel*. I wanted a monster to flash red when hit, messages to fade out of the log, the torch radius to flicker slightly, and monster moves to animate one step at a time instead of teleporting. None of that works with a blocking `getch()`, because the screen only changes when you touch the keyboard.

So I switched to `nodelay` and a `while (1)` loop. The animations came alive, and `htop` showed one core pinned at 100%, spinning on `getch()` returning `ERR`. Then I added naive variable-dt animation (`pos += speed * frame_time`). It behaved differently locally and over SSH: when rendering was slow, frames got longer and the animation steps got coarser and jumpier.

**The fix is to separate two kinds of time: logical turns, which advance only on input, and presentation ticks, which advance at a fixed rate no matter how fast the terminal draws.** That's the classic accumulator loop:

```c
#include <time.h>

#define TICK_HZ 30

static double now_sec(void) {
  struct timespec ts;
  clock_gettime(CLOCK_MONOTONIC, &ts);
  return (double)ts.tv_sec + (double)ts.tv_nsec / 1e9;
}

int main(void) {
  init_terminal();
  generate_map();
  spawn_player();
  compute_fov(player_x, player_y);

  const double dt = 1.0 / TICK_HZ;
  double prev = now_sec();
  double acc = 0.0;
  int running = 1;

  while (running) {
    double cur = now_sec();
    double frame = cur - prev;
    prev = cur;
    if (frame > 0.25) {
      frame = 0.25;
    }
    acc += frame;

    int ch = getch();
    if (ch != ERR) {
      flushinp();
      if (ch == 'q') {
        running = 0;
      } else if (!anim_busy()) {
        player_turn(ch);
      }
    }

    while (acc >= dt) {
      tick();
      acc -= dt;
    }

    erase();
    render_map();
    render_entities();
    refresh();

    double sleep_ms = (dt - acc) * 1000.0;
    if (sleep_ms > 1.0) {
      napms((int)sleep_ms);
    }
  }

  endwin();
  return 0;
}
```

On each pass the loop runs $n = \lfloor A / \Delta t \rfloor$ ticks, where $A$ is the accumulated time. The leftover $A - n\Delta t$ always lands in $[0, \Delta t)$ and carries over to the next frame. **Over any stretch of real time the number of ticks is the same**, whether a frame took 2 ms locally or 80 ms over a congested connection. So a hit flash that lasts 6 ticks always lasts 200 ms.

A few details that only made sense after they broke:

- **`player_turn()` resolves the whole turn immediately.** The player moves, every monster's AI runs, damage is applied. Animations are only queued, and `tick()` plays them back. Game state is never "halfway through a turn," which makes saving and debugging much simpler.
- **`flushinp()` after reading a key.** Without it, holding an arrow key fills the input buffer with auto-repeat events, and the `@` keeps walking for a second after you let go. In a game where one extra step can put you next to an ogre, that's a real problem.
- **The `0.25` clamp.** If the process gets suspended (Ctrl+Z, or a laptop lid closing on the SSH client), `frame` can come back as minutes. Without the clamp the loop tries to catch up thousands of ticks in one go, which is the "spiral of death."
- **Sleeping for `dt - acc`.** This is what brings CPU usage from a pinned core back to roughly idle. Check it in `htop` yourself; the difference is obvious without any precise measurement.

There's also a determinism angle I didn't expect. My torch flicker originally pulled from `map_rng`, the same generator used for combat rolls. So the number of frames rendered changed how many random numbers had been consumed before the next attack, and the same seed with the same key presses gave different fights depending on terminal speed. I fixed it by giving cosmetics their own generator, advanced only inside `tick()`. Gameplay randomness now depends only on the seed and the inputs, and cosmetic randomness depends only on the tick count.

---

## 5. What I'd Do Differently

Some honest notes for anyone trying this:

- **Rejection sampling is fine at this map size**, but it gets wasteful on big, crowded maps. BSP (binary space partitioning) would give more even room spacing and would also make it easy to place stairs "far away."
- **Shadowcasting has a known asymmetry:** sometimes A can see B but B can't see A. For monsters chasing the player, that leads to a monster attacking from a tile the player was never shown. Symmetric shadowcasting variants exist, and switching is next on my list.
- **Every frame I redraw the full map into the ncurses buffer.** That's cheap because ncurses diffs before sending anything. Doing my own dirty-rectangle tracking on top would be premature optimization.

---

The biggest surprise wasn't the algorithms. Shadowcasting looks scary but comes down to a few slope comparisons and one recursive call. **What surprised me was that "turn-based" describes the game rules, not the program.** Once the screen has anything moving on it, you're writing a real-time program again, and the old rules come back: fixed timestep, a clamp on frame time, separate RNGs, and not letting render speed affect game state. It all runs over SSH on a headless box, and that makes me happier than it should.
{% endraw %}
