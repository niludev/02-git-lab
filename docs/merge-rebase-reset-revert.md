# Git: merge, rebase, reset, and revert — Complete Guide

A complete guide with examples, scenarios, comparisons, practice labs, and the questions I had while learning.

Related note: [02-git-local-vs-remote-safety.md](02-git-local-vs-remote-safety.md) (local vs remote, and practicing in the right place).

## Contents

1. [Foundations](#1-foundations)
2. [`git merge`](#2-git-merge)
3. [`git rebase`](#3-git-rebase)
4. [`git reset`](#4-git-reset)
5. [`git revert`](#5-git-revert)
6. [Comparison](#6-comparison)
7. [Practice](#7-practice)
8. [Summary and cheat sheet](#8-summary-and-cheat-sheet)

---

## 1. Foundations

### 1.1 A simple analogy

Imagine you are writing a book:

| Command | Analogy |
|---|---|
| `merge` | You staple two separate drafts together and attach a note explaining it |
| `rebase` | You take your pages and rewrite them as if you wrote them after the latest edit by others |
| `reset` | You **tear out** the last few pages |
| `revert` | You write a new page that says "ignore the change on page 5". Page 5 stays in the book |

### 1.2 Basic ideas you need first

| Idea | Meaning |
|---|---|
| **Commit** | A saved snapshot of your project |
| **Hash** | The commit's ID, like a fingerprint (for example `a1b2c3d`) |
| **Branch** | A label (pointer) that points to one commit |
| **HEAD** | "Where I am now" (usually the latest commit of the current branch) |
| **`HEAD~1`** | One commit before HEAD |
| **Parent** | The commit that came right before a commit |

### 1.3 A branch is just a label

A branch is **a pointer (label) to one commit**. When you make a new commit, the label moves to the new commit.

This idea makes everything below easier.

### 1.4 What is a hash made of?

A hash is made from **everything inside the commit**:

- the snapshot of the files
- the **parent** commit
- the author
- the message
- the time

If any of these changes, the hash changes. This is the key to understanding rebase.

You can see it yourself:

```bash
git cat-file -p <hash>
```

The output has a line `parent ...`. After a rebase, that line is different.

### 1.5 Shared starting point (for merge and rebase)

```
main:     A --- B --- E --- F
                 \
feature:          C --- D
```

Both branches started from B. After that, `main` got E and F, and `feature` got C and D.

---

## 2. `git merge`

### 2.1 What is merge?

**Merge = combine two branches into one.**

Think of a Word file. You make a copy to try some changes. When the changes are good, you bring them back into the original file. That is a merge.

#### How it works

```
main:     A --- B --------- M     <- after merge
                \          /
feature:         C --- D --
```

| Step | What you do |
|---|---|
| 1 | Create a new branch from `main` (called `feature`) |
| 2 | Work on it and make commits (C and D) |
| 3 | Go back to `main` and bring the changes of `feature` into it |

#### Command

```bash
git checkout main        # go to the branch that should RECEIVE the changes
git merge feature        # bring feature into it
```

**Rule:** Always stand on the **target** branch (for example `main`) and type the name of the **source** branch.

#### What it does to the commits

Merge combines two branches into one. It **does not touch any existing commit**.

Using the shared starting point from section 1.5:

```bash
git checkout main
git merge feature
```

Result:

```
main:     A --- B --- E --- F ---- M
                 \              /
feature:          C ---- D ----
```

M is a new **merge commit**. It has two parents (F and D).

#### Facts

| Question | Answer |
|---|---|
| Do hashes change? | No. A, B, C, D, E, F keep the same hash |
| What is new? | One merge commit (M) with two parents |
| Exception | With fast-forward, no new commit is created |
| Does it rewrite history? | No, it only adds |
| Conflicts? | Solve once |
| Safe for pushed branches? | Yes |

#### When to use it

- A feature is finished and you want it in `main`
- You work on a shared branch
- You want to keep the fact that "these commits were one feature" (`--no-ff`)

### 2.2 Two types of merge

| Type | When it happens | Result |
|---|---|---|
| **Fast-forward** | `main` did not change since you created your branch | The label just moves forward. No new commit. |
| **3-way merge** | Both branches have new commits | A new **merge commit** is created. |

#### Scenario 1: Fast-forward

You created `feature` and worked on it. Nobody touched `main` during that time.

```
Before merge:

main:     A --- B
                 \
feature:          C --- D
```

`main` is at B. `feature` started from B and is 2 commits ahead. `main` has nothing new that `feature` does not have.

So the path from `main` to `feature` is **one straight line**. Git does not need to combine anything. It only moves the `main` label to D:

```
After merge:

main, feature:   A --- B --- C --- D
```

| Question | Answer |
|---|---|
| Was a new commit created? | No |
| What does the history look like? | One straight line |
| Why was it easy? | `main` had no changes that could clash with yours |

**Real-life example:** You copied a project, worked on the copy, and the original never changed. Now you put the copy in place of the original.

#### Scenario 2: 3-way merge

You created `feature` and worked on it. But your teammate **also added commits to `main`** in the same time.

```
Before merge:

main:     A --- B --- E --- F
                 \
feature:          C --- D
```

Now two lines grew from B:
- `main` went to F (your teammate's work)
- `feature` went to D (your work)

Git cannot just move a label. If it moved `main` to D, the work in E and F would be lost. So Git must **combine both works**.

It is called "3-way" because Git looks at three points:

| Point | Role |
|---|---|
| **B** | The common ancestor (where the branches split) |
| **F** | The latest state of `main` |
| **D** | The latest state of `feature` |

Git checks what changed from B to F, what changed from B to D, and applies both. The result is a new commit called the **merge commit** (M). It has two parents:

```
After merge:

main:     A --- B --- E --- F ---- M
                 \              /
feature:          C ---- D ----
```

| Question | Answer |
|---|---|
| Was a new commit created? | Yes (M) |
| What does the history look like? | Two lines that meet at M |
| Can there be a conflict? | Yes, if both changed the same line |

#### Real example with files

Your project has `login.py` and `payment.py`.

| Case | What happened on `main`? | What did you do? | Merge type |
|---|---|---|---|
| 1 | Nothing | Changed `login.py` | Fast-forward |
| 2 | Teammate changed `payment.py` | Changed `login.py` | 3-way (no conflict, different files) |
| 3 | Teammate changed line 10 of `login.py` | Also changed line 10 of `login.py` | 3-way **with conflict** |

### 2.3 What is a conflict?

A conflict happens when **both branches changed the same line of the same file**. Git does not know which one is correct.

```
<<<<<<< HEAD
version from main
=======
version from feature
>>>>>>> feature
```

| Part | Meaning |
|---|---|
| Between `<<<<<<< HEAD` and `=======` | The version from the current branch (`main`) |
| Between `=======` and `>>>>>>> feature` | The version from the branch you are merging (`feature`) |

#### How to fix it

| Step | Action |
|---|---|
| 1 | Open the file and decide what should stay |
| 2 | Delete the markers `<<<<`, `====`, `>>>>` |
| 3 | `git add <file>` |
| 4 | `git commit` |

#### Useful commands

| Command | What it does |
|---|---|
| `git merge --abort` | Cancel the merge and go back to before it |
| `git log --graph --oneline` | See the shape of branches and merges |

### 2.4 `git merge --no-ff`

`--no-ff` means: **"Do not fast-forward. Always create a merge commit."**

**Scenario:** `main` did not change, so a normal merge would fast-forward.

```
Before:      main: A --- B
                          \
             feature:      C --- D
```

| Command | Result |
|---|---|
| `git merge feature` | Straight line: `A - B - C - D`. You can no longer see that C and D were on a feature branch. |
| `git merge --no-ff feature` | Creates an extra commit (M). The branch stays visible in history. |

```
After --no-ff:

main:     A --- B -------- M
                 \        /
feature:          C --- D
```

#### Why do teams use it?

- History shows "these 2 commits belong to one feature".
- Teams often want this for Pull Requests.
- It makes **undoing a whole feature** easy (see section 5.2).

#### Commit message editor (nano)

With `--no-ff`, Git creates a merge commit, so it asks you for a message and opens an editor (often `nano`). The default first line (`Merge branch 'feature'`) is good enough.

| Step | Keys | What happens |
|---|---|---|
| 1 | `Ctrl + O` | Write out (save) |
| 2 | `Enter` | Confirm the file name |
| 3 | `Ctrl + X` | Exit, and the merge finishes |

Shortcut: `Ctrl + X`, then `Y`, then `Enter`.

| Question | Answer |
|---|---|
| Can I change the message? | Yes, edit the first line |
| What are the lines starting with `#`? | Git's comments. They are ignored |
| What if I delete all text? | An empty message aborts the merge |
| Skip the editor next time? | `git merge --no-ff feature -m "message"` or `git merge --no-edit --no-ff feature` |

### 2.5 Useful merge commands

| Command | Meaning |
|---|---|
| `git merge feature` | Merge `feature` into the current branch |
| `git merge --no-ff feature` | Always create a merge commit |
| `git merge --abort` | Cancel a merge in progress |

---

## 3. `git rebase`

### 3.1 What is rebase?

**Same goal as merge:** bring the changes of one branch into another.
**Different method:** instead of combining, Git **takes your commits and replays them again, after the latest commit of the other branch.**

**Scenario:** Same as the 3-way case. `main` moved forward (E and F).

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

### 3.2 What do C' and D' mean?

A commit is not only "changes". Every commit has an **address (hash)** made from two things: **its own changes + its parent commit**.

| | Parent | Hash |
|---|---|---|
| C (before rebase) | B | `abc123` |
| C' (after rebase) | F | `xyz789` |

The changes (code) are **the same**, but the parent is different. So Git creates a **new commit with a new hash**. The `'` sign only means "a copy of C with a new parent".

Your code is not lost. It is just applied again on top of a new base.

### 3.3 Duplicate commits are skipped

If a commit's change already exists in the target branch (same diff), rebase skips it:

```
warning: skipped previously applied commit 89559f3
```

Git says: "this work was already done, I will not repeat it". Merge does not do this.

### 3.4 Conflicts during rebase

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

### 3.5 Why do we rebase at all?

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

### 3.6 Golden rule: do not rewrite pushed history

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

### 3.7 Useful rebase commands

| Command | Meaning |
|---|---|
| `git rebase main` | Replay my commits on top of `main` |
| `git rebase --continue` | Continue after fixing a conflict |
| `git rebase --abort` | Cancel the rebase |

---

## 4. `git reset`

### 4.1 What it does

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

### 4.2 Facts

| Question | Answer |
|---|---|
| Do hashes change? | No. A and B are the same. C also keeps its hash, but no branch points to it |
| What is new? | Nothing |
| Does it rewrite history? | Yes, commits leave the branch |
| Can I undo it? | If committed: yes, with `git reflog`. If not committed: no |
| Safe for pushed branches? | **No** |

### 4.3 The three modes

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

### 4.4 When to use it

- A **local** commit that you have not pushed was a mistake
- You want to cancel a bad merge or rebase

### 4.5 How to recover from a mistake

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

## 5. `git revert`

### 5.1 What it does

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

### 5.2 Step-by-step example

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

### 5.3 Facts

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

### 5.4 Reverting a merge commit ("revert M")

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

### 5.5 When to use it

- A commit on a shared or pushed branch has a bug
- A whole merged feature is broken

### 5.6 Revert summary

| Question | Answer |
|---|---|
| What does revert do? | Creates a new commit that does the opposite of an old commit |
| What happens to the old commit? | It stays |
| When should I use it? | A pushed commit or a commit on a shared branch has a bug |
| Difference from reset? | reset **removes** the commit from the branch, revert **adds** a new commit |

---

## 6. Comparison

### 6.1 The four commands at a glance

| Command | What it does | Example | Does the hash change? |
|---|---|---|---|
| **merge** | Joins two branches with a new commit (a merge commit). It does not touch any old commit. | A feature is done and you want it in `main`: `git merge feature` | ❌ No |
| **rebase** | Takes the commits of your branch and rebuilds them after the latest commit of the other branch. History becomes a straight line. | You update your personal branch with the latest `main`: `git rebase main` | ✅ Yes (new copies) |
| **reset** | Moves the branch label back to an older commit, so the later commits are cut off from the branch. | Your local commit was a mistake: `git reset --hard HEAD~1` | ❌ No (they are only cut off) |
| **revert** | Creates a new commit that cancels the effect of an old commit. The old commit stays. | A pushed commit has a bug: `git revert <hash>` | ❌ No (one new commit is added) |

| | Rewrites history? | Safe on pushed commits? |
|---|---|---|
| merge | ❌ | ✅ |
| rebase | ✅ | ❌ |
| reset | ✅ | ❌ |
| revert | ❌ | ✅ |

**Simple rule:**

- **Already pushed?** Use only `merge` and `revert`.
- **Local and a mistake?** `reset` or `rebase` is fine.

### 6.2 Full comparison

| | `merge` | `rebase` | `reset` | `revert` |
|---|---|---|---|---|
| What it does | Combines two branches | Rebuilds commits on a new base | Moves the label back | Creates an opposite commit |
| Hash of old commits | Same | **Changed** (new copies) | Same | Same |
| New commit | Merge commit (none with fast-forward) | Copies of commits | None | One opposite commit |
| Rewrites history? | No | Yes | Yes | No |
| Graph shape | Two lines that meet | One straight line | Commits leave the branch | Straight line with one extra commit |
| Conflicts | Once | Commit by commit | None | Possible |
| On pushed commits | Safe | Not safe | Not safe | Safe |
| How to cancel it | `merge --abort` | `rebase --abort` | `reflog` | Revert the revert |

### 6.3 Which one should I use?

| Situation | Use |
|---|---|
| Feature is done, I want it in `main` | `merge` (or `--no-ff`) |
| Update my personal branch with the latest `main` (not pushed) | `rebase` |
| A local commit was a mistake | `reset` |
| Cancel a bad merge or rebase | `reset --hard` (or `--abort` while it is running) |
| A pushed commit has a bug | `revert` |
| A whole merged feature is broken | `revert -m 1` |
| Shared branch or `main` | `merge` and `revert`, never `rebase` and `reset` |

### 6.4 Two key questions

#### Q1. What is the difference between the graph of merge and rebase?

```
merge:                          rebase:
*   Merge branch 'feature'      * feature: red
|\                              * main: green
| * feature: red                * add config
* | main: green
|/
* add config
```

| | merge | rebase |
|---|---|---|
| Lines | **Two lines** that meet at the merge commit | **One** straight line |
| Meaning | "This work was done in parallel" | "It looks like the work was done one after another" |

#### Q2. Why did the hash of the commit `feature: red` change after rebase?

A hash is like a **fingerprint**. It is made from the whole content of the commit: the file snapshot, the parent, the author, the message and the time. If one of these changes, the fingerprint changes.

| | Parent | Hash |
|---|---|---|
| `feature: red` before rebase | `add config` | for example `a1b2c3d` |
| `feature: red` after rebase | `main: green` | a **new** hash |

The parent changed, so the hash changed. Rebase does **not modify** the old commit (commits never change). It creates a **new commit** and moves the `feature` label to it.

Also, if you fixed a conflict during the rebase, the content of the commit changed too. That changes the hash as well.

#### A nice detail to remember

| Command | Hashes |
|---|---|
| `reset` | The old commit still exists with the **same hash**. If you bring it back with `reflog`, it is exactly the same |
| `rebase` | The old commit still exists, but **a new version with a different hash** is also created |

### 6.5 Understanding a real graph

How to read `git log --oneline --graph --all`:

```
*   2b174e0 (HEAD -> main) Merge branch 'feature'
|\
| * 89559f3 (feature) feature:blue
| * 9b382de Add test file for feature branch
* | f77b6f4 main: green
* | 7f73cf6 edit config
|/
* 8635e6e Add a blank line commit 3
```

| Symbol | Meaning |
|---|---|
| `\|\` | One place where **two lines split** (two parents) |
| Left column | Work on `main` |
| Right column | Work on `feature` |
| `\|/` | Lower down, the two lines **meet again** (the point where they split) |
| `*` with two lines above it | A merge commit |

After `git rebase main` on `feature`:

```
* 5e30290 (HEAD -> feature) Add test file for feature branch
* f77b6f4 (main) main: green
* 7f73cf6 edit config
```

| What happened | Why |
|---|---|
| One straight line | Rebase rebuilt the `feature` commits after `main` |
| `9b382de` became `5e30290` | Its parent changed, so its hash changed |
| `89559f3` disappeared | Its change already existed in `main`, so Git skipped it (`skipped previously applied commit`) |

#### What happens after `reset --hard HEAD~1` on a merge

`HEAD` was the merge commit. `HEAD~1` is its first parent, which is the `main` side (`f77b6f4`). So `main` goes back to before the merge.

| Item | What happened |
|---|---|
| `main` label | Moved back from `2b174e0` to `f77b6f4` |
| `feature` label | Untouched, still on `89559f3` |
| Merge commit `2b174e0` | No branch points to it, but `git reflog` can still find it |

---

## 7. Practice

Use a **new, throwaway folder** for every lab. Do not practice in your real project repo (see [02-git-local-vs-remote-safety.md](02-git-local-vs-remote-safety.md)).

### 7.1 Fast-forward and 3-way (2 minutes)

```bash
mkdir ~/git-lab-1 && cd ~/git-lab-1 && git init -b main
echo "v1" > a.txt && git add . && git commit -m "A"

# --- Fast-forward ---
git checkout -b feature
echo "v2" >> a.txt && git commit -am "C"
git checkout main
git merge feature            # it says: Fast-forward
git log --oneline --graph    # straight line
```

```bash
# --- 3-way ---
git checkout -b feature2
echo "x" > b.txt && git add . && git commit -m "D"
git checkout main
echo "y" > c.txt && git add . && git commit -m "F"   # main changed too
git merge feature2           # editor opens for the merge commit message
git log --oneline --graph    # two lines that meet
```

### 7.2 Rebase (2 minutes)

```bash
mkdir ~/git-lab-2 && cd ~/git-lab-2 && git init -b main
echo "1" > a.txt && git add . && git commit -m "A"

git checkout -b feature
echo "f" > f.txt && git add . && git commit -m "C"

git checkout main
echo "m" > m.txt && git add . && git commit -m "E"

git log --oneline --graph --all     # two lines

git checkout feature
git rebase main                      # C becomes C'
git log --oneline --graph --all     # one straight line, C has a new hash
```

To compare, repeat the same practice and use `git merge main` instead of rebase. Look at `--graph` again.

### 7.3 Reset in practice (1 minute)

```bash
mkdir ~/git-lab-3 && cd ~/git-lab-3 && git init -b main
echo "1" > a.txt && git add . && git commit -m "B"
echo "2" >> a.txt && git commit -am "C"

git log --oneline          # you see B and C
cat a.txt                  # 1 and 2

git reset --hard HEAD~1
git log --oneline          # only B
cat a.txt                  # only 1

git reflog                 # C is still here!
git reset --hard HEAD@{1}  # we brought it back
```

### 7.4 All four commands in one lab (10 minutes)

```bash
mkdir ~/git-lab && cd ~/git-lab
git init -b main
echo "color: blue" > config.txt
git add . && git commit -m "add config"
```

#### Merge with conflict

```bash
git switch -c feature
echo "color: red" > config.txt
git commit -am "feature: red"
git switch main
echo "color: green" > config.txt
git commit -am "main: green"
```

Both branches changed the same line, so Git cannot choose. The conflict is certain. This is on purpose.

| # | Step | What happens |
|---|---|---|
| 1 | **Before running**, write one line: what will `git merge feature` do? | Your guess is useful to compare later |
| 2 | `git merge feature` | Git says `CONFLICT` and the merge stays half-done |
| 3 | `git status` and `cat config.txt` | Status says `both modified: config.txt`. The file has markers |
| 4 | Edit the file | Remove the markers, keep one final line |
| 5 | `git add config.txt` and `git commit --no-edit` | You say "resolved" and the merge commit is created |
| 6 | `git log --oneline --graph --all` | Look at the graph and copy it |

#### Reset (cancel the merge)

```bash
git reset --hard HEAD~1
git log --oneline --all           # write down the hash of "feature: red"
```

`HEAD` is the merge commit. `~1` is its first parent (`main: green`). `feature` is untouched.

#### Rebase with conflict

| # | Step | What happens |
|---|---|---|
| 1 | **Before running**, guess: how will the graph differ from the merge graph? | Write it down |
| 2 | `git switch feature` and `git rebase main` | Git replays `feature: red` after `main: green`. Conflict, and it stops |
| 3 | `git status` | It says `rebase in progress` |
| 4 | Fix the conflict, then `git add config.txt` | Same as in the merge |
| 5 | `git rebase --continue` | Finishes the rebase (an editor may open: save and close) |
| 6 | `git log --oneline --graph --all` | Compare the hash of `feature: red` with the one you wrote down |

#### Revert

```bash
git switch main
git merge feature                 # fast-forward
git log --oneline
git revert HEAD                   # creates a new commit that cancels the last one
git log --oneline                 # old commit is still there, plus a revert commit
```

### 7.5 Questions to answer in your own words

1. What is the difference between the graph shape of merge and rebase?
2. Why did the hash of `feature: red` change after rebase?
3. Why does `reset` keep the same hashes, but `rebase` does not?
4. Why is `revert` safer than `reset` on a pushed branch?

Send your guesses (written before running), both graphs, and your answers to check them.

---

## 8. Summary and cheat sheet

### 8.1 Quick questions and answers

| Question | Short answer |
|---|---|
| What is merge? | Combine two branches into one |
| What is a branch? | A label pointing to a commit |
| Fast-forward? | `main` is behind, just move the label forward |
| 3-way merge? | Both moved forward, combine them and make a merge commit |
| Conflict? | Both changed the same line, you decide which one stays |
| `--no-ff`? | Always create a merge commit so the branch stays visible |
| What does revert M do? | Removes the feature code from `main` using a new commit |
| What is C'? | Same changes as C, with a new parent and a new hash |
| Why not rebase pushed commits? | Hashes change and it clashes with teammates' work |
| Conflicts in rebase? | Solve commit by commit, then `--continue` |
| Why rebase? | Clean, straight history |

### 8.2 One sentence per command

| Command | One sentence |
|---|---|
| `merge` | Join two histories with one extra commit. Nothing old changes |
| `rebase` | Take my commits and rebuild them on top of the latest work. Hashes change |
| `reset` | Move the branch label back. Commits are cut off but keep their hash |
| `revert` | Add a new commit that cancels an old one. Nothing old changes |

### 8.3 Three rules to remember

1. **Already pushed?** Use only `merge` and `revert`.
2. **Local and a mistake?** `reset` or `rebase` is fine.
3. **Before `reset --hard`**, always run `git status`. Uncommitted changes cannot be recovered.

**Advice for now:** Use `merge` (even `--no-ff`) in your projects. Learn `rebase` later when you feel comfortable.

### 8.4 Cheat sheet

| Command | Meaning |
|---|---|
| `git merge feature` | Merge `feature` into the current branch |
| `git merge --no-ff feature` | Merge and always create a merge commit |
| `git merge --abort` | Cancel a merge |
| `git rebase main` | Replay my commits on top of `main` |
| `git rebase --continue` | Continue after fixing a conflict |
| `git rebase --abort` | Cancel a rebase |
| `git reset --soft HEAD~1` | Remove last commit, keep staging and files |
| `git reset --mixed HEAD~1` | Remove last commit and staging, keep files |
| `git reset --hard HEAD~1` | Remove last commit and all changes |
| `git reflog` | See where HEAD has been (to recover lost commits) |
| `git revert <hash>` | Create a commit that cancels `<hash>` |
| `git revert HEAD` | Cancel the last commit |
| `git revert --no-edit <hash>` | Revert without opening the editor |
| `git revert -m 1 <merge-hash>` | Cancel a merge commit |
| `git revert --continue` / `--abort` | Continue or stop a revert that hit a conflict |
| `git log --oneline --graph --all` | See the shape of all branches |
| `git cat-file -p <hash>` | See what is inside a commit (including its parent) |
