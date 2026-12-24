---
layout: post
title: I Built a Tiny Git From Scratch in Python and Now Git Finally Makes Sense
description: Build a tiny Git in Python with blobs, trees, commits and branches, then let the real Git check the repository.
date: 2026-12-24 08:06:41 +0200
categories:
- Projects
- Tutorials
tags:
- git
- python
- version-control
- internals
math: true
---

<!-- autoblogger:video -->
> **Prefer watching?** Here is a short video explainer of this topic.
{: .prompt-tip }

{% include embed/youtube.html id='l86Mp7hWTDw' %}

<!-- /autoblogger:video -->

{% raw %}
I type `git commit` almost on autopilot, but for a long time I couldn't answer a simple question: what is a branch, physically, on my disk? I knew the commands. I also knew the ritual where something goes wrong, I paste three commands from the internet, and I hope that my homework still exists afterwards.

So I tried the approach that usually works for me: build a bad version of the thing myself. The result is `tinygit.py`, a single Python file with no dependencies that can commit, log, branch and checkout.

There is one rule that keeps me honest: **it has to write the same on-disk format as real Git**. If I invented my own format, I could convince myself that anything works. This way, `git fsck` gets to be the judge.

---

## 1. Git Is a Dictionary With Weird Keys

Under the porcelain, Git is a key-value store. You give it some bytes, and it gives you back a key. The key is not chosen by you: it's the SHA-1 hash of the content plus a small header:

```text
<type> <size in bytes>\0<content>
```

Git compresses that with zlib and saves it under `.git/objects`. The first two hex characters of the hash become the folder, and the other 38 become the file name.

```python
import hashlib
import os
import sys
import time
import zlib

GIT = ".git"


def write_object(kind, data):
  store = f"{kind} {len(data)}".encode() + b"\0" + data
  sha = hashlib.sha1(store).hexdigest()
  path = os.path.join(GIT, "objects", sha[:2], sha[2:])
  if not os.path.exists(path):
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "wb") as f:
      f.write(zlib.compress(store))
  return sha


def read_object(sha):
  path = os.path.join(GIT, "objects", sha[:2], sha[2:])
  with open(path, "rb") as f:
    store = zlib.decompress(f.read())
  header, data = store.split(b"\0", 1)
  return header.split()[0].decode(), data
```

A file's content is stored as a `blob`. You can check the format without any of my code:

```bash
echo hello | git hash-object --stdin
printf 'blob 6\0hello\n' | sha1sum
```

Both give `ce013625030ba8dba906f756967f9e9ca394464a`. No timestamp, no username, no randomness.

**Same content means same key, so deduplication comes for free.** If ten commits contain the same unchanged file, there is one blob.

But what if two different files get the same hash? With $n$ objects there are $\frac{n(n-1)}{2}$ pairs, and each pair collides by accident with probability $2^{-160}$. So the chance of any collision is at most

$$
\frac{n(n-1)}{2} \cdot \frac{1}{2^{160}} < \frac{n^2}{2^{161}}
$$

For a billion objects that is around $3 \cdot 10^{-31}$. I'm not going to lose sleep over it. Deliberate SHA-1 collisions are a different story: researchers have produced them, which is why Git uses a hardened SHA-1 and also has a SHA-256 mode.

---

## 2. Trees Give Blobs a Name

Notice what the blob is missing: the file name. A blob is only content. Names live in a `tree` object, which represents one folder. Each entry looks like this:

```text
<mode> <name>\0<20 raw bytes of SHA-1>
```

The mode is `100644` for a normal file, `100755` for an executable and `40000` for a subfolder. A subfolder entry points to another tree, so the whole project becomes a recursive structure:

```python
def write_tree(folder="."):
  entries = []
  for item in os.scandir(folder):
    if item.name == GIT or item.is_symlink():
      continue
    if item.is_dir():
      sha = write_tree(item.path)
      if sha is None:
        continue
      entries.append((item.name + "/", "40000", item.name, sha))
    else:
      with open(item.path, "rb") as f:
        sha = write_object("blob", f.read())
      mode = "100644"
      if os.access(item.path, os.X_OK):
        mode = "100755"
      entries.append((item.name, mode, item.name, sha))

  if not entries and folder != ".":
    return None

  entries.sort(key=lambda e: e[0].encode())
  data = b""
  for _, mode, name, sha in entries:
    data += f"{mode} {name}".encode() + b"\0" + bytes.fromhex(sha)
  return write_object("tree", data)
```

There are two traps here. First, the hash is stored as 20 raw bytes, not as 40 hex characters. Second, the sorting is sneaky: **Git compares folder names as if they ended with `/`**.

Take a folder `src` and a file `src.txt`. A plain sort puts `src` first. But Git compares `src/` with `src.txt`, and `.` (byte 46) comes before `/` (byte 47), so `src.txt` has to go first. That's why the first element of each tuple is a separate sort key.

Returning `None` for an empty folder also explains a classic Git quirk: the index only tracks files, so an empty folder never makes it into a commit. Hence all those `.gitkeep` files.

Reading a tree is the same process in reverse. I flatten it into a dictionary from path to `(mode, sha)`:

```python
def read_tree(sha, prefix=""):
  files = {}
  _, data = read_object(sha)
  while data:
    header, rest = data.split(b"\0", 1)
    mode, name = header.decode().split(" ", 1)
    child, data = rest[:20].hex(), rest[20:]
    path = os.path.join(prefix, name)
    if mode == "40000":
      files.update(read_tree(child, path))
    else:
      files[path] = (mode, child)
  return files
```

The root tree's hash depends on every hash below it. Change one byte in one nested file, and the change bubbles all the way up. This is a Merkle tree, and it means I can compare two entire projects by comparing two strings.

---

## 3. A Branch Is a 41-Byte File

This was the part I actually wanted to understand. A branch is a text file in `.git/refs/heads` that contains a commit hash and a newline: $40 + 1 = 41$ bytes. And `HEAD` is another text file that says which branch you're on.

```python
def init():
  os.makedirs(os.path.join(GIT, "objects"))
  os.makedirs(os.path.join(GIT, "refs", "heads"))
  with open(os.path.join(GIT, "HEAD"), "w") as f:
    f.write("ref: refs/heads/main\n")


def current_ref():
  with open(os.path.join(GIT, "HEAD")) as f:
    return f.read().strip().removeprefix("ref: ")


def read_ref(ref):
  path = os.path.join(GIT, ref)
  if not os.path.exists(path):
    return None
  with open(path) as f:
    return f.read().strip()


def write_ref(ref, sha):
  with open(os.path.join(GIT, ref), "w") as f:
    f.write(sha + "\n")


def branch(name):
  write_ref(f"refs/heads/{name}", read_ref(current_ref()))
```

Creating a branch is one line. **Nothing gets copied; a branch is just a movable pointer to a commit.** That's why it's instant no matter how big the project is.

---

## 4. Commits Tie It Together

A commit is plain text. It names one root tree, its parent commit (if there is one), who made it, when, and why:

```python
def commit(message):
  ref = current_ref()
  parent = read_ref(ref)
  who = f"Tiny Git <tiny@example.com> {int(time.time())} +0000"

  lines = [f"tree {write_tree()}"]
  if parent:
    lines.append(f"parent {parent}")
  lines.append(f"author {who}")
  lines.append(f"committer {who}")
  text = "\n".join(lines) + "\n\n" + message + "\n"

  sha = write_object("commit", text.encode())
  write_ref(ref, sha)
  return sha


def parse_commit(sha):
  _, data = read_object(sha)
  headers, message = data.decode().split("\n\n", 1)
  fields = dict(line.split(" ", 1) for line in headers.split("\n"))
  return fields["tree"], fields.get("parent"), message.strip()


def log():
  sha = read_ref(current_ref())
  while sha:
    _, parent, message = parse_commit(sha)
    print(sha[:7], message)
    sha = parent
```

The order matters: write the objects first, then move the branch. If the program dies halfway, the old branch still points to a complete commit.

Two things clicked for me here. A commit stores a **snapshot**, not a diff; the diff is computed when you ask for it. (Packfiles do use deltas, but that's a storage optimization underneath the model.)

And `log` is literally a linked list traversal. The parent's hash is part of the commit's content, so changing an old commit changes its hash, which changes its child's hash, and so on. **You can't edit history, you can only build a new one and move the pointer.** That's all a rebase does, and it's why the hashes change afterwards.

---

## 5. Checkout, the Scary One

Checkout is the only command here that can destroy your work, so I added a safety check. If the tree hash of the working directory differs from the current commit's tree, it refuses to continue. The Merkle property makes that a single `!=`.

```python
def checkout(name):
  target = read_ref(f"refs/heads/{name}")
  if target is None:
    sys.exit(f"no such branch: {name}")
  old_tree = parse_commit(read_ref(current_ref()))[0]
  if write_tree() != old_tree:
    sys.exit("uncommitted changes, commit them first")

  old = read_tree(old_tree)
  new = read_tree(parse_commit(target)[0])

  for path in old.keys() - new.keys():
    os.remove(path)
    folder = os.path.dirname(path)
    while folder and not os.listdir(folder):
      os.rmdir(folder)
      folder = os.path.dirname(folder)

  for path, (mode, sha) in new.items():
    if old.get(path) == (mode, sha):
      continue
    os.makedirs(os.path.dirname(path) or ".", exist_ok=True)
    with open(path, "wb") as f:
      f.write(read_object(sha)[1])
    permissions = 0o644
    if mode == "100755":
      permissions = 0o755
    os.chmod(path, permissions)

  with open(os.path.join(GIT, "HEAD"), "w") as f:
    f.write(f"ref: refs/heads/{name}\n")


def main():
  command, *args = sys.argv[1:] or ["help"]
  if command == "init":
    init()
  elif command == "commit":
    print(commit(args[0]))
  elif command == "log":
    log()
  elif command == "branch":
    branch(args[0])
  elif command == "checkout":
    checkout(args[0])
  else:
    sys.exit("usage: tinygit.py init|commit|log|branch|checkout")


if __name__ == "__main__":
  main()
```

Files with the same mode and hash on both branches aren't touched at all.

---

## 6. Letting Real Git Be the Judge

Put all the snippets in one file (you need Python 3.9+), then use an empty folder next to it. Please don't test this on a project you care about.

```bash
mkdir demo
cd demo
python3 ../tinygit.py init

echo hello > hello.txt
mkdir src
echo 'print("hi")' > src/main.py
echo notes > src.txt
python3 ../tinygit.py commit "First commit"

python3 ../tinygit.py branch feature
python3 ../tinygit.py checkout feature
echo 'print("new")' > src/extra.py
python3 ../tinygit.py commit "Add extra file"
```

Now switch to the real thing:

```bash
git fsck --full --strict
git log --oneline --graph --all
git ls-tree -r HEAD
git cat-file -p HEAD
```

`git fsck` is the strict one: it checks the hashes, the format of every object and the links between them. What you want is no `error` lines. The log should show two commits, with `feature` one ahead of `main`. Your commit hashes will differ from mine, because the timestamp is part of the content.

The `src` and `src.txt` pair is there on purpose. Remove the `+ "/"` from the sort key, start over in a fresh folder, and `fsck` should complain with `treeNotSorted`.

There is one more surprise. `git status` will claim that every file is both deleted and untracked. The repository isn't broken; **I never wrote an index**. The index, or staging area, is a binary file at `.git/index` that describes the next commit. Git compares `HEAD` with the index, then the index with your files. With no index, everything looks deleted from the first point of view and unknown from the second.

You can ask Git to build it from the last commit:

```bash
git read-tree HEAD
git status
```

Now it should report a clean working tree. If you commit with `tinygit` again, the index becomes stale, so rerun `read-tree`. I understood `git add` better from this missing file than from any diagram: it writes the blob and updates the index, and `commit` turns the index into trees.

---

## 7. What It Doesn't Do

Quite a lot, honestly:

- **No staging area or `.gitignore`.** Every commit takes the whole folder, including your `__pycache__`.
- **No packfiles.** It only reads loose objects, so it can break after `git gc` or on a cloned repository.
- **No merges.** A merge commit is just a commit with several `parent` lines, but combining the files is the hard part.
- **No symlinks, detached `HEAD`, or branch names with `/`.** You also need one commit before you can branch.
- **No locking.** Real Git uses lock files and renames so that two processes don't step on each other.

If you want to continue, I'd start with the index. It's a well-documented binary format, and it would make `git status` work without the extra command.

---

## What I Took From This

Git's commands are confusing, but its data model is small: blobs hold content, trees hold names, commits hold history, and branches are sticky notes pointing at commits.

Now when something goes wrong, I ask a better question than "which command fixes this?". I ask **which pointer moved, and where is the commit it used to point to?** Usually the commit is still sitting in `.git/objects`, and `git reflog` knows its hash. The files I never committed are another story, and no amount of understanding Merkle trees will bring those back.
{% endraw %}
