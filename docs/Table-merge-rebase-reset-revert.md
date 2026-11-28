````markdown
# Git: merge, rebase, reset, revert

## Comparison of the four commands

| Command | What it does | Example | Does the hash change? |
|---|---|---|---|
| **merge** | Joins two branches with a new commit (a merge commit). It does not touch any old commit. | A feature is done and you want it in `main`: `git merge feature` | ❌ No |
| **rebase** | Takes the commits of your branch and rebuilds them after the latest commit of the other branch. History becomes a straight line. | You update your personal branch with the latest `main`: `git rebase main` | ✅ Yes (new copies) |
| **reset** | Moves the branch label back to an older commit, so the later commits are cut off from the branch. | Your local commit was a mistake: `git reset --hard HEAD~1` | ❌ No (they are only cut off) |
| **revert** | Creates a new commit that cancels the effect of an old commit. The old commit stays. | A pushed commit has a bug: `git revert <hash>` | ❌ No (one new commit is added) |

## The differences at a glance

| | Rewrites history? | Safe on pushed commits? |
|---|---|---|
| merge | ❌ | ✅ |
| rebase | ✅ | ❌ |
| reset | ✅ | ❌ |
| revert | ❌ | ✅ |

## Simple rule

- **Already pushed?** Use only `merge` and `revert`.
- **Local and a mistake?** `reset` or `rebase` is fine.

---

## Understanding `revert`

### Analogy

A bank charged you 50 euros by mistake. The bank does **not erase** the transaction. It adds a new transaction that returns the 50 euros. Both transactions stay in the history.

`revert` works the same way: the bad commit is not deleted. A new commit cancels its effect.

### The main idea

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

### Step-by-step example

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

### Why not reset?

To remove B with reset, you would go back to A, and **C would be lost too**.

| | `reset --hard A` | `revert B` |
|---|---|---|
| `bug line` | Removed | Removed |
| `good line` (C) | **Removed** ❌ | Kept ✅ |
| History | Rewritten | Untouched |
| On a pushed commit | ❌ Dangerous | ✅ Safe |

### Why is revert safe for pushed commits?

History is **not changed**. Only one commit is **added**. Your teammate gets it with a normal `git pull`, and nothing clashes. With reset, history would change and you would need a force push.

### Common revert commands

| Goal | Command |
|---|---|
| Cancel the last commit | `git revert HEAD` |
| Cancel a specific commit | `git revert <hash>` |
| Cancel a merge commit | `git revert -m 1 <merge-hash>` |
| Cancel without opening the editor | `git revert --no-edit <hash>` |
| Stop a revert in progress (conflict) | `git revert --abort` |
| Continue after fixing a conflict | `git revert --continue` |

### If there is a conflict

It happens when code changed after the bad commit, and Git cannot cancel it cleanly.

| Step | Action |
|---|---|
| 1 | Fix the file |
| 2 | `git add <file>` |
| 3 | `git revert --continue` |
| Cancel | `git revert --abort` |

### Revert summary

| Question | Answer |
|---|---|
| What does revert do? | Creates a new commit that does the opposite of an old commit |
| What happens to the old commit? | It stays |
| When should I use it? | A pushed commit or a commit on a shared branch has a bug |
| Difference from reset? | reset **removes** the commit from the branch, revert **adds** a new commit |
````