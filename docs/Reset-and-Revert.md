# Git reset and revert: Undoing Changes the Right Way

Part 3 of 5 in the Git notes series.

Series: [01 merge](01-git-merge.md) · [02 rebase](02-git-rebase.md) · [03 reset and revert](03-git-reset-and-revert.md) · [04 comparison and practice](04-git-comparison-and-practice.md) · [05 local vs remote safety](05-git-local-vs-remote-safety.md)

The basic ideas (commit, hash, branch, HEAD, parent) are explained in [01-git-merge.md](01-git-merge.md), section 1.

---

## 1. `git reset`

### 1.1 What it does

Moves the branch label **back to an older commit**. The commits after it are cut off from the branch.

```
Before:    A --- B --- C   <- main
```

```bash
git reset --hard HEAD~1
```

```
After:     A --- B         <- main     (C is no longer on any branch)
```

#### Parts of the command

| Part | Meaning |
|---|---|
| `HEAD` | Where you are now (the latest commit of the current branch) |
| `~1` | One commit back |
| `reset` | Move the branch label |
| `--hard` | Also make your files match that commit (your changes are deleted) |

### 1.2 Facts

| Question | Answer |
|---|---|
| Do hashes change? | No. A and B are the same. C also keeps its hash, but no branch points to it |
| What is new? | Nothing |
| Does it rewrite history? | Yes, commits leave the branch |
| Can I undo it? | If committed: yes, with `git reflog`. If not committed: no |
| Safe for pushed branches? | **No** |

### 1.3 The three modes

Say you go from C back to B:

| Command | Commit C | Staging area | Files in your working directory |
|---|---|---|---|
| `reset --soft HEAD~1` | Removed | **Stays** (ready to commit) | Stay |
| `reset --mixed HEAD~1` (default) | Removed | Cleared | **Stay** |
| `reset --hard HEAD~1` | Removed | Cleared | **Deleted** |

Real example: you just committed, but the message was wrong, or you forgot a file.

| You want | Use |
|---|---|
| Remove the commit, keep the code, commit again | `--soft` |
| Remove the commit and staging, keep the code | `--mixed` |
| Throw everything away | `--hard` |

### 1.4 When to use it

- A **local** commit that you have not pushed was a mistake
- You want to cancel a bad merge or rebase

### 1.5 How to recover from a mistake

```bash
git reflog
# a1b2c3d HEAD@{0}: reset: moving to HEAD~1
# e4f5g6h HEAD@{1}: commit: add login     <- the lost commit

git reset --hard e4f5g6h     # go back to it
```

| Situation | Recoverable? |
|---|---|
| It was committed, then `reset --hard` | Yes, with `reflog` |
| It was not committed (only changed files) | No, gone forever |

**Always run `git status` before `--hard`.**

---

## 2. `git revert`

### 2.1 What it does

Creates a **new commit** that cancels the effect of an old commit. The old commit stays untouched.

```
Before:    A --- B --- C
```

```bash
git revert C
```

```
After:     A --- B --- C --- R
```

R does exactly the opposite of C. If C added a line, R removes that line.

#### Analogy

A bank charged you 50 euros by mistake. The bank does **not erase** the transaction. It adds a new transaction that returns the 50 euros. Both transactions stay in the history.

`revert` works the same way: the bad commit is not deleted. A new commit cancels its effect.

#### The main idea

Every commit is a **change** (a diff). For example, commit B contains this change:

```diff
+ bug line
```

`git revert B` applies the **opposite change** and saves it as a new commit:

```diff
- bug line
```

| | reset | revert |
|---|---|---|
| Direction | Goes **backward** (like rewinding a tape) | Goes **forward** (records a new scene that cancels the old one) |
| Old commit | Is cut off from the branch | Stays where it is |

### 2.2 Step-by-step example

Setup: a file `app.txt` and three commits.

```bash
echo "hello" > app.txt
git add . && git commit -m "A: add hello"

echo "bug line" >> app.txt
git commit -am "B: add bug line"

echo "good line" >> app.txt
git commit -am "C: add good line"
```

| Commit | File content after it |
|---|---|
| A | `hello` |
| B | `hello`, `bug line` |
| C | `hello`, `bug line`, `good line` |

```
A --- B --- C
```

You find out that B has a bug. You want to cancel **only B** and keep the work of C.

**Before:**

```
c3c3c3 C: add good line
b2b2b2 B: add bug line
a1a1a1 A: add hello
```

**Run:**

```bash
git revert b2b2b2
```

Git opens an editor (nano) for the commit message. Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`), or skip the editor:

```bash
git revert --no-edit b2b2b2
```

**After:**

```
d4d4d4 Revert "B: add bug line"     <- new commit
c3c3c3 C: add good line
b2b2b2 B: add bug line              <- still there
a1a1a1 A: add hello
```

File content now:

```
hello
good line
```

| Item | Status |
|---|---|
| `bug line` | Removed |
| `good line` (work of C) | Kept |
| Commit B | Still in history |
| New commit `d4d4d4` | Added |

#### Why not reset?

To remove B with reset, you would go back to A, and **C would be lost too**.

| | `reset --hard A` | `revert B` |
|---|---|---|
| `bug line` | Removed | Removed |
| `good line` (C) | **Removed** ❌ | Kept ✅ |
| History | Rewritten | Untouched |
| On a pushed commit | ❌ Dangerous | ✅ Safe |

### 2.3 Facts

| Question | Answer |
|---|---|
| Do hashes change? | No. C keeps its hash |
| What is new? | One new commit (R) |
| Does it rewrite history? | No, it only adds |
| Conflicts? | Possible (if the code changed after C) |
| Safe for pushed branches? | **Yes** |

#### Why is revert safe for pushed commits?

History is **not changed**. Only one commit is **added**. Your teammate gets it with a normal `git pull`, and nothing clashes. With reset, history would change and you would need a force push.

#### If there is a conflict

It happens when code changed after the bad commit, and Git cannot cancel it cleanly.

| Step | Action |
|---|---|
| 1 | Fix the file |
| 2 | `git add <file>` |
| 3 | `git revert --continue` |
| Cancel | `git revert --abort` |

#### Common revert commands

| Goal | Command |
|---|---|
| Cancel the last commit | `git revert HEAD` |
| Cancel a specific commit | `git revert <hash>` |
| Cancel a merge commit | `git revert -m 1 <merge-hash>` |
| Cancel without opening the editor | `git revert --no-edit <hash>` |
| Stop a revert in progress (conflict) | `git revert --abort` |
| Continue after fixing a conflict | `git revert --continue` |

### 2.4 Reverting a merge commit ("revert M")

**What does "revert M" mean?** The whole feature is **removed from `main`**.

**Scenario:** You merged `feature` into `main`, and then found out it has a bug.

#### With `--no-ff` (you have a merge commit M)

```
main:     A --- B -------- M
                 \        /
feature:          C --- D
```

```bash
git revert -m 1 M
```

```
main:     A --- B -------- M --- R
```

R is a **new commit** that undoes the changes of C and D on `main`. With one command, the whole feature leaves `main`.

| Part | Meaning |
|---|---|
| `M` | The hash of the merge commit |
| `-m 1` | A merge commit has two parents. `-m 1` means: "Use parent 1 (the main line, `main`) as the base, and cancel the changes that came from parent 2 (`feature`)" |

| Question | Answer |
|---|---|
| Is the feature code removed from `main`? | Yes |
| Is the `feature` branch deleted? | No. It is still there. You can fix it and merge again |
| Is history deleted? | No. R is only a new commit that does the opposite |

#### Without `--no-ff` (fast-forward)

```
main:  A --- B --- C --- D
```

There is no M. You must revert C and D one by one (`git revert D C`). If the feature had 20 commits, you need 20 reverts. **This is where `--no-ff` helps.**

### 2.5 When to use it

- A commit on a shared or pushed branch has a bug
- A whole merged feature is broken

### 2.6 Revert summary

| Question | Answer |
|---|---|
| What does revert do? | Creates a new commit that does the opposite of an old commit |
| What happens to the old commit? | It stays |
| When should I use it? | A pushed commit or a commit on a shared branch has a bug |
| Difference from reset? | reset **removes** the commit from the branch, revert **adds** a new commit |

---

Previous: [02-git-rebase.md](02-git-rebase.md) · Next: [04-git-comparison-and-practice.md](04-git-comparison-and-practice.md)