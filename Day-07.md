[Day-07.md](https://github.com/user-attachments/files/36328793/Day-07.md)

# Day 7 — Git Merging and Merge Conflicts

| S. No. | Topic |
|:---:|---|
| 1 | Practical Overview |
| 2 | Learning Objectives |
| 3 | Prerequisites and Starting Point |
| 4 | What is Merging? |
| 5 | Part A – Fast-Forward Merge |
| 6 | Part B – (ORT) Non-Fast-Forward Merge |
| 7 | What is a Merge Conflict? |
| 8 | Merge Conflict Demonstration |


---

# Day 7 — Merging and Merge Conflicts (Part 3)

## 1. Practical overview

| Item | Details |
|---|---|
| Day | 7 |
| Topic | Branch merging, fast-forward and non-fast-forward merges, merge conflicts |
| Operating system | Windows |
| Terminal | Git Bash |
| Skill level | Beginner |
| Project folder | `git-practice` (used on Days 5 and 6) |
| Objective | Merge both feature branches into `main`, then create and resolve a merge conflict |
| Expected outcome | `main` contains the about and contact pages; a conflict between `branch-A` and `branch-B` is resolved and committed |


> **Important — `main` vs `master`:** This guide uses `main`. If your repository uses `master`, replace `main` with `master` in every command. Check with `git branch --show-current`.

## 2. Learning objectives

After completing this practical, you will be able to:

- Explain what merging is and why it is needed.
- Merge a branch into `main` using `git merge`.
- Explain the difference between a **fast-forward** and a **non-fast-forward** merge.
- Explain what the `ort` merge strategy is and how a three-way merge uses a merge base.
- Explain what a merge conflict is and when it happens.
- Create a merge conflict on purpose.
- Read the conflict markers `<<<<<<<`, `=======` and `>>>>>>>`.
- Resolve a conflict manually, then stage and commit the resolution.
- Cancel a merge safely with `git merge --abort`.

---

## 3. Prerequisites and starting point

This practical continues from Day 6. Your repository must have three branches: `main`, `feature-about` and `feature-contact`.

### Step 3.1 — Check your starting point

**Aim:** Confirm the repository is in the state Day 7 expects.

```bash
cd ~/git-practice
git status
git branch
git log --oneline 
```

| Command | Meaning |
|---|---|
| `cd ~/git-practice` | Goes to the project folder |
| `git status` | Confirms there are no uncommitted changes |
| `git branch` | Lists the three branches |
| `git log --oneline ` | Shows the two branches diverging from `main` |

<img width="992" height="603" alt="image" src="https://github.com/user-attachments/assets/b7b4e706-5005-427f-b672-9f2155a36657" />


---

## 4. What is merging?

**Merging** combines the changes from one branch into another. You normally merge a finished feature branch **into** `main`.

```text
Before merge                          After merge

main      A---B                       main      A---B---M
               \                                     \ /
feature         C---D                  feature        C---D
```

### The golden rule of `git merge`

> **`git merge <name>` merges the branch `<name>` INTO the branch you are currently on.**

So to put the about page into `main`, first **switch to `main`**, then run `git merge feature-about`.

### Two kinds of merge

| Type | When it happens | Result |
|---|---|---|
| **Fast-forward** | The target branch (`main`) has **no new commits** since the feature branch was created | Git simply moves the `main` pointer forward. No new commit is created and the history stays a straight line |
| **Non-fast-forward** (three-way merge) | **Both** branches have new commits since they split | Git combines both histories and creates a new **merge commit** with two parents |

```text
FAST-FORWARD                                  NON-FAST-FORWARD (ORT)

Before:   main                                Before:       main
            |                                                 |
        A---B                                              A---B---E
             \                                                  \
              C---D  <- feature                                  C---D  <- feature

After:                main                    After:        A---B---E---M  <- main
                        |                                        \     /
        A---B---C---D                                             C---D
```

In our practical:

- **Part A:** `feature-about` is merged first. `main` has not moved, so this is a **fast-forward**.
- **Part B:** `feature-contact` is merged next. By then `main` has moved (it received the about page), so this is a **non-fast-forward** merge.

---

## 5. Part A — Fast-forward merge

### Step 5.1 — Switch to `main`

**Aim:** Move to the branch that will **receive** the changes.

```bash
git switch main
ls
```

**Expected output:**

<img width="875" height="306" alt="image" src="https://github.com/user-attachments/assets/fa23b313-d410-4a02-b5b5-93477b196a20" />


### Step 5.2 — Merge `feature-about`

**Aim:** Bring the about page into `main`.

```bash
git merge feature-about
```

| Part | Meaning |
|---|---|
| `git merge` | Combines another branch into the current branch |
| `feature-about` | The branch whose changes we want to bring in |

**Expected output:**

<img width="817" height="255" alt="image" src="https://github.com/user-attachments/assets/f7328869-4658-4a3f-91dd-9dc883ff1031" />


### Step 5.3 — Verify the merge

**Aim:** Confirm that `main` now contains the about page.

```bash
ls
cat about.html
git log --oneline --graph --decorate --all
```

**Expected output** (IDs will differ):

<img width="878" height="548" alt="image" src="https://github.com/user-attachments/assets/fdd5431b-746b-4f40-a155-7f677994e568" />


Check these points:

- `about.html` is now in `main`.
- `main` and `feature-about` point to the **same commit** (`9f8e7d6`).
- `feature-contact` still has its own separate commit.


**Result:** The about page was merged into `main` with a fast-forward merge.

---

## 6. Part B — Non-fast-forward merge

### Step 6.1 — Merge `feature-contact`

**Aim:** Bring the contact page into `main`, which has already moved ahead.

Make sure you are still on `main`:

```bash
git branch --show-current
git merge feature-contact -m "Merge branch 'feature-contact' into main"
```

| Part | Meaning |
|---|---|
| `git branch --show-current` | Confirms we are on `main` |
| `git merge feature-contact` | Merges `feature-contact` into `main` |
| `-m "..."` | Provides the merge commit message so Git does not open a text editor |

**Why is this different from Part A?** `main` now contains the about-page commit, and `feature-contact` contains the contact-page commit. Both have commits the other lacks, so Git cannot just move a pointer. It must create a **merge commit**.

**Expected output:**

<img width="1088" height="376" alt="image" src="https://github.com/user-attachments/assets/611fb8c8-500e-4b8f-9f7c-85b502457ac0" />


> **"ort" strategy:** This is the name of Git's modern default method for combining two branches. It is explained in detail in Steps 6.3 and 6.4 below.

> **No conflict here:** The two branches changed **different files** (`about.html` and `contact.html`), so Git merged them automatically.


### Step 6.2 — Verify the merge

**Aim:** See both pages in `main` and the merge commit in history.

```bash
ls
git log --oneline --graph --decorate --all
```

**Expected output** (IDs will differ):

<img width="998" height="401" alt="image" src="https://github.com/user-attachments/assets/f7d9ed96-bf9e-41a6-8f67-56447550b0f1" />


**How to read it:**

- The top commit `d4e5f6a` is the **merge commit**. The two lines joining below it show that it has **two parents**.
- `main` now contains README, about page and contact page.

### Step 6.3 — Inspect the merge commit and its two parents

**Aim:** Prove that the merge commit created by the `ort` strategy has two parents.

```bash
git log -1 --pretty=format:"Merge commit: %h%nParents: %p%n"
git show --no-patch --oneline HEAD^1
git show --no-patch --oneline HEAD^2
```

| Part | Meaning |
|---|---|
| `git log -1` | Shows only the latest commit |
| `--pretty=format:"..."` | Prints chosen details: `%h` is the short commit ID and `%p` lists the short IDs of the **p**arents |
| `HEAD^1` | The **first parent**: the branch you were on when you merged (`main`) |
| `HEAD^2` | The **second parent**: the branch you merged in (`feature-contact`) |
| `git show --no-patch --oneline` | Shows one line describing that commit, without its file changes |

**Expected output** (IDs will differ):

<img width="928" height="415" alt="image" src="https://github.com/user-attachments/assets/0df5f8fb-5462-46f4-9305-965b73568236" />


A normal commit has one parent. This merge commit has **two**, which is what joins the two histories.


### Step 6.4 — Find the merge base and understand the `ort` strategy

**Aim:** See the common starting point that Git used to combine the two branches.

```bash
git merge-base HEAD^1 HEAD^2
git show --no-patch --oneline $(git merge-base HEAD^1 HEAD^2)
```

| Part | Meaning |
|---|---|
| `git merge-base A B` | Prints the ID of the **most recent commit that both A and B share** (the common ancestor) |
| `HEAD^1 HEAD^2` | The two parents of the merge commit |
| `$(...)` | Runs the inner command first and puts its result into the outer command |

**Expected output** (IDs will differ):
<img width="645" height="242" alt="image" src="https://github.com/user-attachments/assets/bae99c71-648d-44b5-8e6f-5d4a77504e2e" />



The common ancestor is `Update README with practical description`, the commit from which `feature-about` and `feature-contact` were created on Day 6.


#### What is the `ort` merge strategy?

A **merge strategy** is the method Git uses to combine two sets of changes. `ort` stands for **"Ostensibly Recursive's Twin"**. It is the **default strategy** in Git 2.34 and newer. It replaced the older `recursive` strategy, and does the same job faster and more safely.

When you ran `git merge feature-contact`, `ort` performed a **three-way merge**:

```text
                 BASE  (merge base: common ancestor)
                /    \
               /      \
       OURS (main)   THEIRS (feature-contact)
               \      /
                \    /
               MERGE RESULT
```

| Step | What Git does |
|---|---|
| 1 | Finds the **merge base**, the last commit both branches share |
| 2 | Compares **base → ours** (what `main` changed) |
| 3 | Compares **base → theirs** (what `feature-contact` changed) |
| 4 | Combines both sets of changes automatically where they do not overlap |
| 5 | Reports a **conflict** where both sides changed the same part differently |
| 6 | If there is no conflict, creates a **merge commit** with two parents |

This is exactly why the conflict demonstration in Section 8 happens: both branches changed the same line relative to the same base.

| Strategy | Notes |
|---|---|
| `ort` | Default for merging **two** branches in modern Git. Good at handling renamed files and large histories |
| `recursive` | The previous default. In modern Git, asking for `recursive` actually uses `ort` |
| `ours` | Records a merge but **keeps only your branch's content** and ignores the other branch's changes completely |
| `octopus` | Used automatically when merging **more than two** branches at once |

> **Do not confuse `-s ours` with `-X ours`.**
> `-s ours` is a *strategy* that discards everything from the other branch.
> `-X ours` is an *option* given to `ort` that only prefers your side **when there is a conflict**; non-conflicting changes from both branches are still merged.

You can choose the strategy and its options yourself:

```bash
git merge -s ort feature-x          # explicitly ask for the ort strategy
git merge -X ours feature-x         # on conflict, prefer the current branch's version
git merge -X theirs feature-x       # on conflict, prefer the incoming branch's version
```

> **Warning:** `-X ours` and `-X theirs` resolve conflicts **automatically without asking you**. They can silently throw away someone's work. Beginners should resolve conflicts manually, as we do in Section 8.

> **Good to know:** You normally never type `-s ort`, because it is already the default. Seeing `Merge made by the 'ort' strategy.` simply confirms that Git did a normal automatic three-way merge.

### Step 6.5 — Delete the merged branches (cleanup)

**Aim:** Remove feature branches whose work is now safely in `main`.

```bash
git branch -d feature-about feature-contact
git branch
```

| Part | Meaning |
|---|---|
| `-d` | **D**elete a branch, but **only if it is fully merged**. Git refuses otherwise, which protects your work |
| `feature-about feature-contact` | Names of the branches to delete |

**Expected output:**

```text
Deleted branch feature-about (was 9f8e7d6).
Deleted branch feature-contact (was a1b2c3d).
* main
```

> **Is the work lost?** No. The commits are part of `main`'s history now. Only the label (pointer) was removed.

> **Warning:** `git branch -D` (capital D) deletes a branch **even if it is not merged**, which can lose work. Use lowercase `-d` as a habit.

![Screenshot 9 – Delete Merged Branches](../assets/images/day-07/day7-09-delete-merged-branches.png)

> **Screenshot 9:** Git Bash showing both branches deleted and only `main` remaining.

**Result:** Both features are now in `main`: one via fast-forward, one via a merge commit.

---

## 7. What is a merge conflict?

A **merge conflict** happens when two branches change the **same part of the same file** in different ways. Git cannot decide which version is correct, so it stops and asks **you** to decide.

| Situation | Conflict? |
|---|---|
| Branches change **different files** | No |
| Branches change **different lines** of the same file | No |
| Branches change the **same line** of the same file differently | **Yes** |
| One branch edits a file the other deleted | **Yes** |

> **Conflicts are normal.** They are not errors or signs that you did something wrong. They happen all the time in team projects.

---

## 8. Merge conflict demonstration

We will now create a conflict on purpose using three branches:

- `main` — holds the original file.
- `branch-A` — changes line 2 one way.
- `branch-B` — changes the **same line 2** another way.

```text
                    branch-A   B1  (Project Lead: Asha)
                              /
main     ... ---- T ---------+
                              \
                    branch-B   B2  (Project Lead: Ravi)

T = commit "Add team file" (the common starting point)
```

Then we merge `branch-A` into `branch-B` and resolve the conflict.

> **Before you begin:** You must be on `main` with a clean working tree. Check with `git branch --show-current` and `git status`.

### Step 8.1 — Create a common file on `main`

**Aim:** Create a file both branches will start from.

```bash
git switch main
echo "Team Project" > team.txt
echo "Project Lead: To be decided" >> team.txt
echo "Status: Planning" >> team.txt
cat team.txt
```

| Command | Meaning |
|---|---|
| `git switch main` | Makes sure we are on `main` |
| `echo "..." > team.txt` | Creates the file with line 1 |
| `echo "..." >> team.txt` | Appends line 2 and line 3 |
| `cat team.txt` | Displays the file |

**Expected output:**

```text
Team Project
Project Lead: To be decided
Status: Planning
```

Line 2 (`Project Lead: To be decided`) is the line both branches will change.

![Screenshot 10 – Create team.txt](../assets/images/day-07/day7-10-create-team-file.png)

> **Screenshot 10:** Git Bash showing the content of `team.txt`.

### Step 8.2 — Commit the common file

**Aim:** Save the file so that both branches share it as their starting point.

```bash
git add team.txt
git commit -m "Add team file"
```

**Expected output:**

```text
[main b5c6d7e] Add team file
 1 file changed, 3 insertions(+)
 create mode 100644 team.txt
```

> **Why commit first?** A branch starts from a **commit**. The file must be committed on `main` before the branches are created, or the branches will not contain it.

![Screenshot 11 – Commit team.txt](../assets/images/day-07/day7-11-commit-team-file.png)

> **Screenshot 11:** Git Bash showing the commit of `team.txt` on `main`.

### Step 8.3 — Create `branch-A`

**Aim:** Create the first branch from `main`.

```bash
git switch -c branch-A
git branch --show-current
```

**Expected output:**

```text
Switched to a new branch 'branch-A'
branch-A
```

![Screenshot 12 – Create branch-A](../assets/images/day-07/day7-12-create-branch-a.png)

> **Screenshot 12:** Git Bash showing `Switched to a new branch 'branch-A'`.

### Step 8.4 — Modify line 2 on `branch-A` and commit

**Aim:** Change the project lead line to **Asha**.

```bash
sed -i 's/Project Lead: To be decided/Project Lead: Asha/' team.txt
cat team.txt
git add team.txt
git commit -m "Set project lead to Asha"
```

| Part | Meaning |
|---|---|
| `sed -i` | A text tool that edits a file **i**n place |
| `'s/old/new/'` | **S**ubstitute: replace the `old` text with the `new` text |
| `cat team.txt` | Shows the result |
| `git add` and `git commit` | Stage and save the change on `branch-A` |

> **Prefer to edit by hand?** You can run `notepad team.txt`, change line 2 to `Project Lead: Asha`, save and close the window. The result must be identical.

**Expected output:**

```text
Team Project
Project Lead: Asha
Status: Planning
[branch-A c3d4e5f] Set project lead to Asha
 1 file changed, 1 insertion(+), 1 deletion(-)
```

![Screenshot 13 – Modify and Commit on branch-A](../assets/images/day-07/day7-13-branch-a-commit.png)

> **Screenshot 13:** Git Bash showing the edited file and the commit on `branch-A`.

### Step 8.5 — Return to `main`

**Aim:** Go back to the original state so `branch-B` starts from the same point as `branch-A`.

```bash
git switch main
cat team.txt
```

**Expected output:**

```text
Switched to branch 'main'
Team Project
Project Lead: To be decided
Status: Planning
```

The file shows the **original** line again. This proves the change from `branch-A` is isolated on that branch.

> **Important:** Do not create `branch-B` from `branch-A`. If you did, `branch-B` would already contain Asha's change and there would be no conflict.

![Screenshot 14 – Back on main](../assets/images/day-07/day7-14-back-on-main.png)

> **Screenshot 14:** Git Bash showing the original line on `main`.

### Step 8.6 — Create `branch-B`

**Aim:** Create the second branch from the same commit.

```bash
git switch -c branch-B
git branch
```

**Expected output:**

```text
Switched to a new branch 'branch-B'
  branch-A
* branch-B
  main
```

![Screenshot 15 – Create branch-B](../assets/images/day-07/day7-15-create-branch-b.png)

> **Screenshot 15:** Git Bash showing the branch list with `branch-B` selected.

### Step 8.7 — Modify the same line differently and commit

**Aim:** Change line 2 to **Ravi** on `branch-B`.

```bash
sed -i 's/Project Lead: To be decided/Project Lead: Ravi/' team.txt
cat team.txt
git add team.txt
git commit -m "Set project lead to Ravi"
```

**Expected output:**

```text
Team Project
Project Lead: Ravi
Status: Planning
[branch-B e6f7a8b] Set project lead to Ravi
 1 file changed, 1 insertion(+), 1 deletion(-)
```

Now both branches changed line 2 in different ways:

| Branch | Line 2 |
|---|---|
| `main` (original) | `Project Lead: To be decided` |
| `branch-A` | `Project Lead: Asha` |
| `branch-B` | `Project Lead: Ravi` |

![Screenshot 16 – Modify and Commit on branch-B](../assets/images/day-07/day7-16-branch-b-commit.png)

> **Screenshot 16:** Git Bash showing the edited file and the commit on `branch-B`.

### Step 8.8 — Merge `branch-A` into `branch-B`

**Aim:** Try to combine the two conflicting changes.

You are on `branch-B`. Confirm and merge:

```bash
git branch --show-current
git merge branch-A
```

> **Remember the rule:** `git merge branch-A` merges `branch-A` **into the branch you are on** (`branch-B`).

**Expected output:**

```text
branch-B
Auto-merging team.txt
CONFLICT (content): Merge conflict in team.txt
Automatic merge failed; fix conflicts and then commit the result.
```

**What happened?**

- Git tried to merge automatically (`Auto-merging team.txt`).
- Both branches changed line 2 differently, so it reported `CONFLICT`.
- The merge is **paused**. Nothing is lost, and you must now resolve it.

> **Your prompt may change.** Git Bash often adds `(branch-B|MERGING)` to the prompt while a merge is unfinished.

![Screenshot 17 – Merge Conflict](../assets/images/day-07/day7-17-merge-conflict-message.png)

> **Screenshot 17:** Git Bash showing the `CONFLICT (content)` message.

### Step 8.9 — Observe the conflict

**Aim:** See how Git describes the problem.

```bash
git status
```

**Expected output:**

```text
On branch branch-B
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   team.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

`both modified: team.txt` means both branches changed this file.

![Screenshot 18 – Status During Conflict](../assets/images/day-07/day7-18-status-unmerged.png)

> **Screenshot 18:** Git Bash showing `You have unmerged paths` and `both modified: team.txt`.

Now look at the file:

```bash
cat team.txt
```

**Expected output:**

```text
Team Project
<<<<<<< HEAD
Project Lead: Ravi
=======
Project Lead: Asha
>>>>>>> branch-A
Status: Planning
```

Git has written **both versions** into the file, with markers around them.

![Screenshot 19 – Conflict Markers](../assets/images/day-07/day7-19-conflict-markers.png)

> **Screenshot 19:** Git Bash showing the conflict markers inside `team.txt`.

### Understanding the conflict markers

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | **Start** of the conflict. The lines below are from the branch you are on (`HEAD` = `branch-B`) |
| `=======` | **Divider** between the two versions |
| `>>>>>>> branch-A` | **End** of the conflict. The lines above the divider and below `=======` come from `branch-A` |

```text
<<<<<<< HEAD              <-- start: your current branch
Project Lead: Ravi        <-- version from branch-B (HEAD)
=======                   <-- divider
Project Lead: Asha        <-- version from branch-A (incoming)
>>>>>>> branch-A          <-- end: the branch being merged in
```

> **Critical:** These markers are **not** part of your project. They are instructions for you. You must delete all three marker lines (`<<<<<<<`, `=======`, `>>>>>>>`) and keep only the correct final text.

### Step 8.10 — Open the conflicting file and edit it

**Aim:** Decide what the final content should be.

```bash
notepad team.txt
```

> **Notes:**
> - Notepad opens as a normal Windows window.
> - If your Git Bash prompt does not return, finish by saving and closing Notepad.
> - You can use VS Code instead: `code team.txt`.

In the editor you will see the conflict section. Several outcomes are possible:

| Choice | Result |
|---|---|
| Keep only `branch-B`'s line | `Project Lead: Ravi` |
| Keep only `branch-A`'s line | `Project Lead: Asha` |
| Combine both | `Project Lead: Asha and Ravi (co-leads)` |

For this practical, we combine both.

![Screenshot 20 – Open File in Editor](../assets/images/day-07/day7-20-open-in-editor.png)

> **Screenshot 20:** The editor window showing the conflict markers inside `team.txt`.

### Step 8.11 — Remove the Git conflict markers

**Aim:** Produce the final, correct file.

Edit the file so that it contains **exactly** these three lines and nothing else:

```text
Team Project
Project Lead: Asha and Ravi (co-leads)
Status: Planning
```

That means you must delete:

1. The line `<<<<<<< HEAD`
2. The line `Project Lead: Ravi`
3. The line `=======`
4. The line `Project Lead: Asha`
5. The line `>>>>>>> branch-A`

…and type the new line `Project Lead: Asha and Ravi (co-leads)` in their place.

Save the file (**Ctrl + S**) and close the editor. Then check it in Git Bash:

```bash
cat team.txt
grep -nE '^(<<<<<<<|=======|>>>>>>>)' team.txt
```

| Command | Meaning |
|---|---|
| `cat team.txt` | Shows the final content |
| `grep -nE '...' team.txt` | Searches for any leftover marker line and prints its line number |

**Expected output:**

```text
Team Project
Project Lead: Asha and Ravi (co-leads)
Status: Planning
```

The `grep` command should print **nothing**. If it prints a line, a marker is still in the file; open the file again and remove it.

> **Warning:** If you commit a file that still contains `<<<<<<<` markers, the markers become part of your project and may break your code.

![Screenshot 21 – Resolved File](../assets/images/day-07/day7-21-resolved-file.png)

> **Screenshot 21:** Git Bash showing the clean `team.txt` and no output from `grep`.

### Step 8.12 — Stage and commit the resolution

**Aim:** Tell Git the conflict is solved, then finish the merge.

```bash
git add team.txt
git status
git commit -m "Merge branch-A into branch-B and resolve conflict in team.txt"
```

| Command | Meaning |
|---|---|
| `git add team.txt` | Marks the conflict as **resolved** by staging the fixed file |
| `git status` | Should now say all conflicts are fixed |
| `git commit -m "..."` | Completes the merge by creating the merge commit |

**Expected output:**

```text
On branch branch-B
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
        modified:   team.txt

[branch-B f8a9b0c] Merge branch-A into branch-B and resolve conflict in team.txt
```

![Screenshot 22 – Commit the Resolution](../assets/images/day-07/day7-22-commit-resolution.png)

> **Screenshot 22:** Git Bash showing `All conflicts fixed but you are still merging` and the merge commit.

### Step 8.13 — Verify the final result

**Aim:** Confirm the merge is complete and the history is correct.

```bash
git status
cat team.txt
git log --oneline --graph --decorate --all
```

**Expected output** (the lines below the shown part will be your earlier commits; IDs will differ):

```text
On branch branch-B
nothing to commit, working tree clean
Team Project
Project Lead: Asha and Ravi (co-leads)
Status: Planning
*   f8a9b0c (HEAD -> branch-B) Merge branch-A into branch-B and resolve conflict in team.txt
|\
| * c3d4e5f (branch-A) Set project lead to Asha
* | e6f7a8b Set project lead to Ravi
|/
* b5c6d7e (main) Add team file
*   d4e5f6a Merge branch 'feature-contact' into main
...
```

**How to read it:**

- `branch-B` has a merge commit with **two parents**: the Ravi commit and the Asha commit.
- The two lines of work split at `Add team file` and join again at the merge commit.
- `main` has not changed yet; it still stays at `Add team file`.

![Screenshot 23 – Final Verification](../assets/images/day-07/day7-23-final-verification.png)

> **Screenshot 23:** Git Bash showing a clean status, the final file content and the merge graph.

### Step 8.14 — Bring the resolved work into `main`

**Aim:** Make the resolved version available on `main`.

```bash
git switch main
git merge branch-B
cat team.txt
git log --oneline --graph --decorate --all
```

**Expected output:**

```text
Switched to branch 'main'
Updating b5c6d7e..f8a9b0c
Fast-forward
 team.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
Team Project
Project Lead: Asha and Ravi (co-leads)
Status: Planning
```

This is a **fast-forward** merge because `main` had not moved since `branch-B` was created. This final step also confirms that the resolution you made is now part of the main project.

![Screenshot 24 – Merge into Main](../assets/images/day-07/day7-24-merge-into-main.png)

> **Screenshot 24:** Git Bash showing `Fast-forward` and the resolved file on `main`.

**Result:** The conflict between `branch-A` and `branch-B` was created, understood, resolved by hand, committed, and the final result was brought into `main`.

---

## 9. If you get stuck during a conflict

| Problem | What to do |
|---|---|
| You want to cancel the merge and go back to before it started | Run `git merge --abort`. Your branch returns to its previous state |
| You are not sure which files are in conflict | Run `git status` and look under **Unmerged paths** |
| `git commit` opens a text editor | Press **Esc**, type `:wq` and press **Enter** to save the default merge message; or always use `git commit -m "..."` |
| Markers remain after you commit | Edit the file, remove the markers, then `git add` and `git commit` again |
| You cannot find the markers | Run `grep -n '<<<<<<<' team.txt` |

> **Safe to experiment:** `git merge --abort` is your safety button. Use it whenever you want to start the conflict again.

---

## 10. Important concepts to remember

| Concept | Key point |
|---|---|
| Merge | Combines changes from one branch into the current branch |
| Merge direction | `git merge X` merges **X into the branch you are on** |
| Fast-forward merge | Target branch has not moved; Git only moves the pointer; no merge commit |
| Non-fast-forward merge | Both branches have new commits; Git creates a merge commit |
| Merge commit | A commit with **two parents** that joins two histories |
| Merge base | The most recent commit that two branches share; found with `git merge-base` |
| `ort` strategy | Git's default three-way merge strategy (base, ours, theirs); replaced `recursive` |
| `-X ours` / `-X theirs` | Options that auto-prefer one side on conflicts; use with care |
| Merge conflict | Both branches changed the same part of the same file |
| `<<<<<<< HEAD` | Start of conflict; shows your current branch's version |
| `=======` | Divider between the two versions |
| `>>>>>>> branch-name` | End of conflict; shows the incoming branch's version |
| Resolve | Edit the file, remove all markers, keep the correct content |
| `git merge --abort` | Cancels an unfinished merge safely |
| `git branch -d` | Deletes a merged branch safely |

### Commands used today

| Command | Purpose |
|---|---|
| `git merge <branch>` | Merge a branch into the current branch |
| `git merge <branch> -m "msg"` | Merge and set the merge commit message |
| `git merge --abort` | Cancel a merge in progress |
| `git merge-base A B` | Show the common ancestor of two commits |
| `git merge -s ort <branch>` | Explicitly choose the `ort` strategy (it is already the default) |
| `git branch -d <branch>` | Delete a fully merged branch |
| `git status` | Shows `Unmerged paths` during a conflict |
| `git add <file>` | Marks a conflicted file as resolved |
| `git commit -m "msg"` | Completes the merge |
| `git log --oneline --graph --decorate --all` | Shows merge history as a graph |



---


## Result

Both feature branches were merged into `main`, the first with a fast-forward merge and the second with a non-fast-forward merge that created a merge commit, whose two parents and merge base were inspected to explain the `ort` strategy. A merge conflict was then deliberately produced by changing the same line of `team.txt` differently on `branch-A` and `branch-B`. The conflict was observed through `git merge` and `git status`, the conflict markers were interpreted and removed manually, and the resolution was staged and committed. The final history was verified using `git log --oneline --graph --decorate --all`.

---

