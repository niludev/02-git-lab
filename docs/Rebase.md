# Git rebase: Rebuild Commits for a Clean History

Part 2 of 5 in the Git notes series.

Series: [01 merge](01-git-merge.md) · [02 rebase](02-git-rebase.md) · [03 reset and revert](03-git-reset-and-revert.md) · [04 comparison and practice](04-git-comparison-and-practice.md) · [05 local vs remote safety](05-git-local-vs-remote-safety.md)

The basic ideas (commit, hash, branch, HEAD, parent) are explained in [01-git-merge.md](01-git-merge.md), section 1.

---

## 1. `git rebase`

### 1.1 What is rebase?

**Same goal as merge:** bring the changes of one branch into another.
**Different method:** instead of combining, Git **takes your commits and replays them again, after the latest commit of the other branch.**

**Scenario:** Same as the 3-way case in [01-git-merge.md](01-git-merge.md), section 2.2. `main` moved forward (E and F).

```
Before:

main:     A --- B --- E --- F
                 \
feature:          C --- D
```

#### With merge

```bash
git checkout feature
git merge main
```

```
feature:  A --- B --- E --- F
                 \           \
                  C --- D --- M
```

One extra commit (M). History has two lines.

#### With rebase

```bash
git checkout feature
git rebase main
```

```
main:     A --- B --- E --- F
                              \
feature:                       C' --- D'
```

Git takes C and D and puts **new copies (C' and D')** after F. It is as if you had started your work from F.

After that, merging into `main` is a straight line, so it is a **fast-forward**:

```bash
git checkout main
git merge feature     # fast-forward
```

```
main:  A --- B --- E --- F --- C' --- D'
```

#### Merge vs Rebase

| | `merge` | `rebase` |
|---|---|---|
| History | Branches are visible | One straight line |
| New commit | Creates a merge commit | None, but commits are **copied** (hash changes) |
| Changes history? | No, safe | Yes |
| Readability | Busier | Cleaner |
| Conflicts | Solve once | You may solve for every commit |

#### Facts

| Question | Answer |
|---|---|
| Do hashes change? | **Yes**, for the rebased commits (C and D become C' and D'). A, B, E, F stay the same |
| Why? | Their parent changed |
| What is new? | Copies of the commits, no merge commit |
| Does it rewrite history? | Yes |
| Conflicts? | Commit by commit, maybe several times |
| Safe for pushed branches? | **No** |

#### When to use it

- You want to update your personal branch with the latest `main` (and you have not pushed it)
- You want a clean, straight history

### 1.2 What do C' and D' mean?

A commit is not only "changes". Every commit has an **address (hash)** made from two things: **its own changes + its parent commit**.

| | Parent | Hash |
|---|---|---|
| C (before rebase) | B | `abc123` |
| C' (after rebase) | F | `xyz789` |

The changes (code) are **the same**, but the parent is different. So Git creates a **new commit with a new hash**. The `'` sign only means "a copy of C with a new parent".

Your code is not lost. It is just applied again on top of a new base.

### 1.3 Duplicate commits are skipped

If a commit's change already exists in the target branch (same diff), rebase skips it:

```
warning: skipped previously applied commit 89559f3
```

Git says: "this work was already done, I will not repeat it". Merge does not do this.

### 1.4 Conflicts during rebase

It is like merge, with one big difference: it goes **commit by commit**.

**Scenario:** You have 2 commits (C and D), and both conflict with `main`.

| Step | What Git says | What you do |
|---|---|---|
| `git rebase main` | "Conflict while applying C. I stopped." | Fix the file |
| | | `git add file` |
| | | `git rebase --continue` |
| | "Now applying D. Conflict again." | Fix, `add`, `--continue` |
| | Done | |

If you get lost: `git rebase --abort` and everything goes back to how it was before the rebase.

| | merge | rebase |
|---|---|---|
| Conflicts | Solve **once** | May solve **for each commit** |

So if you have 20 commits and many conflicts, merge is easier.

#### The meaning of "ours" and "theirs" is reversed

When you rebase `feature` onto `main`, Git replays your commit on top of `main`:

| Marker | During merge | During rebase |
|---|---|---|
| `<<<<<<< HEAD` | The branch you are on (`main`) | The base you are building on (`main`) |
| `>>>>>>> name` | The branch you merge in (`feature`) | Your own commit that is being applied |

The markers look the same, but "us" and "them" are swapped. For most fixes it does not matter: you keep the final lines you want.

### 1.5 Why do we rebase at all?

One main reason: **a clean, straight history.**

After weeks of work, with many "bring main into feature" merges:

```
Very busy:
*   Merge main into feature
|\
| * fix typo
* |  Merge main into feature
|\|
| * add login
```

With rebase:

```
Clean:
* add login
* fix typo
* ...
```

| Reason | Explanation |
|---|---|
| Readability | `git log` reads like a story |
| No useless merge commits | No "Merge main into feature" ten times |
| Finding bugs | `git bisect` is easier on a straight line |

**If rebase feels hard, it is fine to use merge.** Merge is safer and fully enough while learning.

### 1.6 Golden rule: do not rewrite pushed history

> **Never rebase or reset commits that you already pushed and others may use.**

#### Why? A scenario with rebase

| Step | You | Your teammate |
|---|---|---|
| 1 | Push `feature` (C, D with old hashes) | Runs `git pull`. Now has old C and D and works on them (makes commit G) |
| 2 | Rebase, which creates C' and D' (new hashes) | Still has old C and D |
| 3 | `git push --force` (history changed) | Old C and D are deleted on the server! |
| 4 | | When they pull, Git sees C' and D' and also their own C and D. It tries to merge both: **duplicate commits and fake conflicts** |

The problem: Git thinks C and C' are two different changes, even though they are the same work.

The same problem happens with `reset` on a pushed commit. Use `revert` instead.

#### Which one should I use?

| Situation | Use |
|---|---|
| My own branch, not pushed yet | `rebase` |
| Update my feature with the latest `main` before a PR | `rebase` |
| Shared branch or `main` | `merge` |
| I want to keep branch history visible | `merge --no-ff` |

### 1.7 Useful rebase commands

| Command | Meaning |
|---|---|
| `git rebase main` | Replay my commits on top of `main` |
| `git rebase --continue` | Continue after fixing a conflict |
| `git rebase --abort` | Cancel the rebase |

---

Previous: [01-git-merge.md](01-git-merge.md) · Next: [03-git-reset-and-revert.md](03-git-reset-and-revert.md)