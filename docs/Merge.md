# Git merge: Foundations, Fast-Forward, 3-Way Merge, Conflicts, and --no-ff

Part 1 of 5 in the Git notes series.

Series: [01 merge](01-git-merge.md) · [02 rebase](02-git-rebase.md) · [03 reset and revert](03-git-reset-and-revert.md) · [04 comparison and practice](04-git-comparison-and-practice.md) · [05 local vs remote safety](05-git-local-vs-remote-safety.md)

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
- It makes **undoing a whole feature** easy (see [03-git-reset-and-revert.md](03-git-reset-and-revert.md), section 2.4).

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

Next: [02-git-rebase.md](02-git-rebase.md)