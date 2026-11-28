# Git Safety: Local vs Remote, and Practicing in the Right Place

Two safety notes after practicing merge, rebase, and reset in a real repo.

Related guide: [01-git-merge-rebase-reset-revert.md](01-git-merge-rebase-reset-revert.md).

---

## 1. Two places exist

| Place | Name | Where it is |
|---|---|---|
| **Local** | `main`, `feature` | On your computer |
| **Remote** | `origin/main` | On GitHub |

`origin/main` is only a **note on your computer** that says: "The last time I synced with GitHub, `main` was at this commit."

It is not live. It updates only when you run `git fetch` or `git pull`.

### Reading a real log

```
* f77b6f4 (HEAD -> main) main: green
* 7f73cf6 edit config
* a1bd516 (origin/main, origin/HEAD) add config
```

| Commit | Status |
|---|---|
| `a1bd516 add config` | On your computer **and** on GitHub |
| `7f73cf6 edit config` | **Local only** |
| `f77b6f4 main: green` | **Local only** |

So local `main` is **2 commits ahead** of `origin/main`. `git status` says the same:

```
Your branch is ahead of 'origin/main' by 2 commits.
```

---

## 2. Note 1: You practiced in your real repo

The lab said to create a new, throwaway folder (`~/git-lab`). Practicing happened inside the real DevOps repo instead. That repo has study notes, test files, and an `origin` on GitHub.

### Why does it matter?

| Reason | Explanation |
|---|---|
| The repo is your **portfolio** | Everything you push is visible on GitHub |
| Practice commits mix with real work | Commits like `edit config`, `main: green`, and `feature:blue` mean nothing to someone viewing your portfolio |
| Risk of mistakes | If you ran `reset` or `rebase` on a pushed commit, it could break shared history |

### Why was nothing broken this time?

`reset --hard` and `rebase` only touched **local, unpushed commits** (`7f73cf6`, `f77b6f4`, the merge commit, and the feature commits).

- Nobody else had copies of those commits
- GitHub was never touched
- Rewriting local history is safe

**Golden rule:** Rewriting history (`reset`, `rebase`) is only safe on commits you have **not pushed yet**.

---

## 3. Note 2: `main` is ahead of `origin/main`

### What is the danger?

If you run:

```bash
git push
```

the 2 practice commits (`edit config` and `main: green`) go to GitHub. Because you only moved forward (fast-forward), GitHub accepts them without a warning. After that, they are part of public history. Removing them needs a `revert` or a force push.

### What about the `feature` branch?

| Branch | Status |
|---|---|
| `feature` | Local only, not on GitHub |
| `git push` (no branch name) | Pushes only the current branch |
| `git push origin feature` | Sends `feature` to GitHub as well |

Do not push `feature` unless you want to. It is technically safe (it is a new branch, no force needed), but it only adds clutter to a portfolio repo.

---

## 4. How to check the state

| Command | What it shows |
|---|---|
| `git status` | "ahead of origin/main by 2 commits" |
| `git log origin/main..main --oneline` | **Only** the unpushed commits (the 2 commits) |
| `git branch -a` | Local and remote branches |

---

## 5. How to clean up (if you do not want the practice commits)

First, make sure the 2 commits are only practice and contain no real work:

```bash
git log origin/main..main --oneline
git show 7f73cf6
git show f77b6f4
```

Then:

| Goal | Command |
|---|---|
| Return `main` to the state of GitHub | `git switch main`, then `git reset --hard origin/main` |
| Delete the practice branch | `git branch -D feature` |

| Note | Explanation |
|---|---|
| `reset --hard origin/main` | **Throws away** the 2 local commits and their changes. Your files become the same as GitHub. If you want to keep anything, first run `git branch backup` |
| `branch -D` | Deletes the branch without checking whether it was merged. Fine for practice |

If you want to keep the commits, but not on `main`:

```bash
git branch lab-experiments      # keeps the current commits on a separate branch
git switch main
git reset --hard origin/main    # cleans main
```

---

## 6. Always practice in a throwaway repo

```bash
mkdir ~/git-lab && cd ~/git-lab
git init -b main
```

| Benefit | Explanation |
|---|---|
| No remote | `git push` cannot send anything anywhere |
| Safe to break | You can delete the whole folder when done |
| Your portfolio stays clean | Only real work reaches GitHub |

---

## 7. Pushing a feature branch and merging it into `main`

The normal order of work:

```
commit -> push feature -> Pull Request (or local merge) -> pull main -> delete feature
```

### Step 0: check the state first

```bash
git status
git log origin/main..HEAD --oneline    # commits that are not pushed yet
```

If `main` has local practice commits and `feature` is built on top of them, pushing `feature` sends those commits too. Clean them first (section 5) if you do not want them on GitHub.

### Step 1: commit what is left

```bash
git add .
git commit -m "descriptive message"
```

### Step 2: push `feature`

```bash
git push -u origin feature
```

| Part | Meaning |
|---|---|
| `origin` | GitHub |
| `feature` | The branch name |
| `-u` | Remember which remote branch this branch tracks. After this, plain `git push` is enough |

Because this is a new branch that was never pushed, no `--force` is needed.

### Step 3: merge into `main` (two ways)

#### Way A: merge locally

```bash
git switch main
git pull                        # get the latest from GitHub
git merge --no-ff feature       # merge, with a merge commit
git push                        # send it
```

#### Way B: Pull Request on GitHub (recommended for a portfolio)

| Step | Action |
|---|---|
| 1 | Open the repo on GitHub. A **Compare & pull request** button appears for `feature` |
| 2 | Base: `main`, compare: `feature`. Write a title and description |
| 3 | **Create pull request** |
| 4 | Read the changes (Files changed tab) |
| 5 | **Merge pull request** (the default creates a merge commit, like `--no-ff`) |

Then sync your local repo:

```bash
git switch main
git pull
```

| | Way A | Way B (PR) |
|---|---|---|
| Speed | Faster | A few more clicks |
| History on GitHub | A merge commit without explanation | A PR with a title and description (more professional) |
| Habit | Good for practice | **What companies use** |

### Step 4: clean up after the merge

```bash
git branch -d feature                 # delete locally
git push origin --delete feature      # delete on GitHub (or the Delete branch button in the PR)
```

| Command | Difference |
|---|---|
| `-d` | Deletes only if the branch was merged (safe) |
| `-D` | Deletes by force |

### If something goes wrong

| Problem | Cause | Fix |
|---|---|---|
| `push` rejected | GitHub has commits that you do not have | `git pull`, then `push` again |
| Conflict during merge | Both changed the same line | Fix the file, `git add`, `git commit` |
| You want to cancel the merge | | `git merge --abort` |
| You merged locally and want to go back (not pushed) | | `git reset --hard HEAD~1` |

---

## 8. Quick summary

| Question | Answer |
|---|---|
| What is `origin/main`? | A local note of where `main` was on GitHub |
| What does "ahead" mean? | You have commits that are not pushed yet |
| Why was reset/rebase safe? | It only touched unpushed commits |
| Where is the danger? | One accidental `git push` sends practice commits to your portfolio |
| What should I do next time? | Practice in a separate folder like `~/git-lab` |

### Rules to remember

1. **Before `git push`**, run `git status` and `git log origin/main..main --oneline`. Check what you are about to send.
2. **Rewrite history** (`reset`, `rebase`) **only** on unpushed commits.
3. **Practice** in a throwaway repo, never in your portfolio repo.
4. **Before `reset --hard`**, create a backup branch if you are unsure: `git branch backup`.

### Cheat sheet

| Command | Meaning |
|---|---|
| `git status` | Shows if you are ahead or behind the remote |
| `git log origin/main..main --oneline` | Lists commits that are not pushed yet |
| `git branch -a` | Lists local and remote branches |
| `git branch backup` | Saves the current commit on a new branch (safety net) |
| `git reset --hard origin/main` | Makes local `main` identical to GitHub (discards local commits) |
| `git branch -D feature` | Force-deletes the local branch `feature` |
| `git fetch` | Updates `origin/main` without changing your files |
| `git push -u origin feature` | Pushes a new branch and sets it to track the remote |
| `git push origin --delete feature` | Deletes the branch on GitHub |
| `git branch -d feature` | Deletes a merged local branch |
