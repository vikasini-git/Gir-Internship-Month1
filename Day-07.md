[Day-07final.md](https://github.com/user-attachments/files/36391412/Day-07final.md)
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


#### Understanding the "ort" strategy

When Git merges two branches that **both** have new commits, it uses a **merge strategy**. The default strategy in modern Git is called **ort**. That is why you saw `Merge made by the 'ort' strategy.`

In simple words, `ort` works like this:

1. Git finds the commit where the two branches split (their common starting point).
2. It checks what `main` changed after that point, and what `feature-contact` changed after that point.
3. If the changes do **not overlap** (different files, or different lines), Git combines them automatically.
4. Git creates a **merge commit** with two parents. These are the two lines that join in the graph in Step 6.2.
5. If both branches changed the **same line** differently, Git stops and reports a **conflict**. You will see this in Section 8.

> **Nothing extra to type.** A normal `git merge` already uses `ort`. The older default was called `recursive` and did the same job.

### Step 6.3 — Delete the merged branches (cleanup)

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

<img width="717" height="336" alt="image" src="https://github.com/user-attachments/assets/85f6b5ff-f492-46e1-b204-0bbb8579868e" />


> **Is the work lost?** No. The commits are part of `main`'s history now. Only the label (pointer) was removed.

> **Warning:** `git branch -D` (capital D) deletes a branch **even if it is not merged**, which can lose work. Use lowercase `-d` as a habit.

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

> **Before you begin:** You must be on `main` with a clean working tree. Check with `git branch` and `git status`.

### Step 8.1 — Create a common file on `main`

**Aim:** Create a file both branches will start from.

```bash
git checkout main
echo "Team Project" > team.txt
echo "Project Lead: To be decided" >> team.txt
echo "Status: Planning" >> team.txt
cat team.txt
```

| Command | Meaning |
|---|---|
| `git checkout main` | Makes sure we are on `main` |
| `echo "..." > team.txt` | Creates the file with line 1 |
| `echo "..." >> team.txt` | Appends line 2 and line 3 |
| `cat team.txt` | Displays the file |

**Expected output:**

<img width="763" height="558" alt="image" src="https://github.com/user-attachments/assets/c376184b-488a-4aa0-9891-ab171bce4aef" />

Line 2 (`Project Lead: To be decided`) is the line both branches will change.

### Step 8.2 — Commit the common file

**Aim:** Save the file so that both branches share it as their starting point.

```bash
git add team.txt
git commit -m "Add team file"
```

**Expected output:**

<img width="1336" height="347" alt="image" src="https://github.com/user-attachments/assets/f7899e08-e6b7-40ce-9340-e040c09c46d9" />

> **Why commit first?** A branch starts from a **commit**. The file must be committed on `main` before the branches are created, or the branches will not contain it.

### Step 8.3 — Create `branch-A`

**Aim:** Create the first branch from `main`.

```bash
git checkout -b branch-A
git branch
```

**Expected output:**

<img width="723" height="281" alt="image" src="https://github.com/user-attachments/assets/8fd54748-5d00-43a6-bad5-2c9dc3598008" />

### Step 8.4 — Modify line 2 on `branch-A` and commit

**Aim:** Change the project lead line to **Vikasini**.

```bash
echo "Team Project" > team.txt
echo "Project Lead: Asha" >> team.txt
echo "Status: Planning" >> team.txt
cat team.txt
git add team.txt
git commit -m "Set project lead to Asha"
```

| Part | Meaning |
|---|---|
| `echo "Team Project" > team.txt` | `>` **overwrites** the file with the first line |
| `echo "..." >> team.txt` | `>>` **appends** the next lines. Only line 2 is different from the original |
| `cat team.txt` | Shows the result |
| `git add` and `git commit` | Stage and save the change on `branch-A` |

> **Prefer to edit by hand?** You can run `notepad team.txt`, change line 2 to `Project Lead: Asha`, save and close the window. The result must be the same.

**Expected output:**

<img width="1385" height="648" alt="image" src="https://github.com/user-attachments/assets/7004d2e7-8ffc-4be1-bc52-407f2ee80f5e" />

### Step 8.5 — Return to `main`

**Aim:** Go back to the original state so `branch-B` starts from the same point as `branch-A`.

```bash
git checkout main
cat team.txt
```

**Expected output:**

<img width="778" height="350" alt="image" src="https://github.com/user-attachments/assets/6e5cb158-4ab5-4094-842b-14c9041a0a71" />

The file shows the **original** line again. This proves the change from `branch-A` is isolated on that branch.

> **Important:** Do not create `branch-B` from `branch-A`. If you did, `branch-B` would already contain Vikasini's change and there would be no conflict.


### Step 8.6 — Create `branch-B`

**Aim:** Create the second branch from the same commit.

```bash
git checkout -b branch-B
git branch
```

**Expected output:**

<img width="773" height="302" alt="image" src="https://github.com/user-attachments/assets/495b1348-5dd7-44bc-8c30-aed01d063f86" />


### Step 8.7 — Modify the same line differently and commit

**Aim:** Change line 2 to **Shivani** on `branch-B`.

```bash
echo "Team Project" > team.txt
echo "Project Lead: Shivani" >> team.txt
echo "Status: Planning" >> team.txt
cat team.txt
git add team.txt
git commit -m "Set project lead to Ravi"
```

Now both branches changed line 2 in different ways:

| Branch | Line 2 |
|---|---|
| `main` (original) | `Project Lead: To be decided` |
| `branch-A` | `Project Lead: Asha` |
| `branch-B` | `Project Lead: Ravi` |

<img width="1395" height="683" alt="image" src="https://github.com/user-attachments/assets/75dd5f3c-89f1-4c20-ba25-0556c102ad82" />


### Step 8.8 — Merge `branch-A` into `branch-B`

**Aim:** Try to combine the two conflicting changes.

You are on `branch-B`. Now merge `branch-A` into it:

```bash
git merge branch-A
```

> **Remember the rule:** `git merge branch-A` merges `branch-A` **into the branch you are on** (`branch-B`).

**What happened?**

- Git tried to merge automatically (`Auto-merging team.txt`).
- Both branches changed line 2 differently, so it reported `CONFLICT`.
- The merge is **paused**. Nothing is lost, and you must now resolve it.

> **Your prompt may change.** Git Bash often adds `(branch-B|MERGING)` to the prompt while a merge is unfinished.

<img width="867" height="272" alt="image" src="https://github.com/user-attachments/assets/6d2a19c3-709a-40a8-9329-2e6baa457955" />


### Step 8.9 — Observe the conflict

**Aim:** See how Git describes the problem.

```bash
git status
```

**Expected output:**

<img width="990" height="418" alt="image" src="https://github.com/user-attachments/assets/635c2709-c24e-4e2b-8f77-fbfe8bd18073" />


Now look at the file:

```bash
cat team.txt
```

**Expected output:**

<img width="1018" height="348" alt="image" src="https://github.com/user-attachments/assets/14170e1a-6d6b-4485-950e-746022bc0e12" />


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
code team.txt
```

> **Notes:**
> - Notepad opens as a normal Windows window.
> - If your Git Bash prompt does not return, finish by saving and closing Notepad.
> - You can use Notepad instead: `notepad team.txt`.

In the editor you will see the conflict section. Several outcomes are possible:

| Choice | Result |
|---|---|
| Keep only `branch-B`'s line | `Project Lead: Shivani` |
| Keep only `branch-A`'s line | `Project Lead: Vikasini` |
| Combine both | `Project Lead: Vikasini and Shivani (co-leads)` |

For this practical, we combine both.

<img width="1883" height="532" alt="image" src="https://github.com/user-attachments/assets/2506d031-f59c-4132-8467-3ba1e661ec41" />


### Step 8.11 — Remove the Git conflict markers

**Aim:** Produce the final, correct file.

Edit the file so that it contains **exactly** these three lines and nothing else:

```text
Team Project
Project Lead: Vikasini and Shivani (co-leads)
Status: Planning
```

That means you must delete:

1. The line `<<<<<<< HEAD`
2. The line `Project Lead: Shivani`
3. The line `=======`
4. The line `Project Lead: Vikasini`
5. The line `>>>>>>> branch-A`

…and type the new line `Project Lead: Vikasini and Shivani (co-leads)` in their place.

Save the file (**Ctrl + S**) and close the editor. Then check it in Git Bash:

```bash
cat team.txt
```

| Command | Meaning |
|---|---|
| `cat team.txt` | Shows the final content |

Read the output carefully. There must be **no** line starting with `<<<<<<<`, `=======` or `>>>>>>>`. If you still see one, open the file again and remove it.

> **Warning:** If you commit a file that still contains `<<<<<<<` markers, the markers become part of your project and may break your code.

<img width="820" height="273" alt="image" src="https://github.com/user-attachments/assets/a354c887-2a39-4a5b-b0bf-aec89f17bba4" />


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

<img width="1192" height="453" alt="image" src="https://github.com/user-attachments/assets/044e9758-0799-482a-ae11-b873b65eb0d4" />


### Step 8.13 — Verify the final result

**Aim:** Confirm the merge is complete and the history is correct.

```bash
git status
cat team.txt
git log --oneline --graph --decorate --all
```

**Expected output**

<img width="1296" height="732" alt="image" src="https://github.com/user-attachments/assets/f09e0592-eb45-48b2-8fe9-0166c5c8f188" />

**How to read it:**

- `branch-B` has a merge commit with **two parents**: the Ravi commit and the Asha commit.
- The two lines of work split at `Add team file` and join again at the merge commit.
- `main` has not changed yet; it still stays at `Add team file`.

### Step 8.14 — Bring the resolved work into `main`

**Aim:** Make the resolved version available on `main`.

```bash
git checkout main
git merge branch-B
cat team.txt
git log --oneline --graph --decorate --all
```

**Expected output:**

<img width="1343" height="835" alt="image" src="https://github.com/user-attachments/assets/01f7386a-5f89-49a8-bf99-252ed15a9708" />


This is a **fast-forward** merge because `main` had not moved since `branch-B` was created. This final step also confirms that the resolution you made is now part of the main project.

**Result:** The conflict between `branch-A` and `branch-B` was created, understood, resolved by hand, committed, and the final result was brought into `main`.

---

## 9. If you get stuck during a conflict

| Problem | What to do |
|---|---|
| You want to cancel the merge and go back to before it started | Run `git merge --abort`. Your branch returns to its previous state |
| You are not sure which files are in conflict | Run `git status` and look under **Unmerged paths** |
| `git commit` opens a text editor | Press **Esc**, type `:wq` and press **Enter** to save the default merge message; or always use `git commit -m "..."` |
| Markers remain after you commit | Edit the file, remove the markers, then `git add` and `git commit` again |
| You cannot find the markers | Run `cat team.txt` and look for the lines starting with `<<<<<<<`, `=======` and `>>>>>>>` |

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
| `ort` strategy | Git's default way of merging two branches that both have new commits |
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
| `git branch -d <branch>` | Delete a fully merged branch |
| `git status` | Shows `Unmerged paths` during a conflict |
| `git add <file>` | Marks a conflicted file as resolved |
| `git commit -m "msg"` | Completes the merge |
| `git log --oneline --graph --decorate --all` | Shows merge history as a graph |


## Result

Both feature branches were merged into `main`, the first with a fast-forward merge and the second with a non-fast-forward merge that created a merge commit (Git reported the `ort` strategy). A merge conflict was then deliberately produced by changing the same line of `team.txt` differently on `branch-A` and `branch-B`. The conflict was observed through `git merge` and `git status`, the conflict markers were interpreted and removed manually, and the resolution was staged and committed. The final history was verified using `git log --oneline --graph --decorate --all`.

---



