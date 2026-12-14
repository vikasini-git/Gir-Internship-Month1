# Day 6 — Git Branching


| S. No. | Topic |
|:---:|---|
| 1 | Practical Overview |
| 2 | Learning Objectives |
| 3 | Prerequisites and Starting Point |
| 4 | Git History |
| 5 | What is a Branch and Why Use One? |
| 6 | List Branches |
| 7 | Create a Branch |
| 8 | Switch to a Branch |
| 9 | Make a Commit on `feature-about` |
| 10 | See Branch Isolation in Action |
| 11 | Create and Switch in One Command |


---

# Day 6 — Git Branching (Part 2)

## 1. Practical overview

| Item | Details |
|---|---|
| Day | 6 |
| Topic | Git branching |
| Operating system | Windows |
| Terminal | Git Bash |
| Skill level | Beginner |
| Project folder | `git-practice` (created on Day 5) |
| Objective | View commit history, then create two feature branches and commit one file on each |
| Expected outcome | A repository with `main`, `feature-about` and `feature-contact` branches, each holding its own commit |

> **Important — Screenshots:** Take each screenshot from **your own** Git Bash window and save it with the file name shown in the placeholder.

> **Important — `main` vs `master`:** This guide uses `main`. If `git status` on Day 5 showed `On branch master`, replace `main` with `master` in every command that mentions it. Check your branch name any time with `git branch --show-current`.

## 2. Learning objectives

After completing this practical, you will be able to:

- Read history with `git log`, `git log --oneline` and `git log --oneline --graph --decorate --all`.
- Explain what a branch is and why teams use branches.
- List branches using `git branch`.
- Create a branch using `git branch <name>`.
- Switch branches using `git switch <name>`.
- Create and switch in one step using `git switch -c <name>`.
- Commit work on a feature branch without affecting `main`.
- Prove that branches are isolated by switching between them.

---

## 3. Prerequisites and starting point

This practical continues from Day 5. You need:

- Git Bash opened in the `git-practice` folder.
- A repository with **two commits** and a clean working tree.

### Step 3.1 — Check your starting point

**Aim:** Make sure your repository is in the correct state before you begin.

```bash
cd ~/git-practice
pwd
git status
git branch --show-current
git log --oneline
```

| Command | Meaning |
|---|---|
| `cd ~/git-practice` | Goes to the project folder from anywhere (`~` means your home folder) |
| `pwd` | Confirms you are in the right folder |
| `git status` | Confirms there are no uncommitted changes |
| `git branch --show-current` | Prints only the name of your current branch |
| `git log --oneline` | Shows the commits you made on Day 5 |

**Expected output:**

```text
/c/Users/YourName/git-practice
On branch main
nothing to commit, working tree clean
main
7c8d9e0 Update README with practical description
3f2a1bc Add README file
```

> **If `git status` shows uncommitted changes:** Commit them with `git add .` followed by `git commit -m "Save pending changes"`, then continue.
>
> **If the folder or commits are missing:** You did not finish Day 5. Complete Day 5 first, because the Day 6 and Day 7 outputs depend on it.

<img width="936" height="401" alt="image" src="https://github.com/user-attachments/assets/f99f2540-c49c-4777-969d-d55aeb0c5ff2" />


---

## 4. Git history

Every commit you make is stored in the repository's history. `git log` lets you read that history.

### Step 4.1 — Full history with `git log`

**Aim:** View complete details of each commit.

```bash
git log
```

**Expected output** (IDs, name, email and dates will be your own):

```text
commit 7c8d9e0a1b2c3d4e5f60718293a4b5c6d7e8f901 (HEAD -> main)
Author: Your Name <your-email@example.com>
Date:   Mon Dec 14 10:30:00 2026 +0530

    Update README with practical description

commit 3f2a1bc9d8e7f6a5b4c3d2e1f0a9b8c7d6e5f4a3
Author: Your Name <your-email@example.com>
Date:   Mon Dec 14 10:20:00 2026 +0530

    Add README file
```

| Field | Meaning |
|---|---|
| `commit 7c8d9e0...` | The unique 40-character ID (hash) of the commit |
| `(HEAD -> main)` | `HEAD` is where you are now; the arrow shows that you are on branch `main` |
| `Author` | Who made the commit (from your `git config`) |
| `Date` | When the commit was made |
| Indented text | The commit message |

> **Tip:** `git log` opens a viewer. Press **Space** for the next page and **q** to quit.

<img width="940" height="425" alt="image" src="https://github.com/user-attachments/assets/8b82e20a-179a-4b14-b785-be5dfd62d86a" />


### Step 4.2 — Short history with `--oneline`

**Aim:** View a compact summary of history.

```bash
git log --oneline
```

| Part | Meaning |
|---|---|
| `--oneline` | Shows one line per commit: a short ID and the message |

**Expected output:**

```text
7c8d9e0 (HEAD -> main) Update README with practical description
3f2a1bc Add README file
```

<img width="970" height="198" alt="image" src="https://github.com/user-attachments/assets/06575c59-77da-4bd4-992a-c25c89130082" />

---

## 5. What is a branch and why use one?

A **branch** is an independent line of development. It lets you work on something new without disturbing the stable version of the project.

Technically, a branch is just a lightweight **pointer** to a commit. Creating a branch is instant and uses almost no space.

### Why do developers use branches?

| Reason | Explanation |
|---|---|
| **Safe experiments** | You can try new ideas without breaking working code |
| **Parallel work** | Different people (or you, on different tasks) work at the same time |
| **Clean main branch** | `main` always holds stable, working code |
| **Easy reviews** | A feature can be reviewed as a group before it joins `main` |
| **Easy undo** | If a feature fails, you simply delete the branch |

### Branch diagram

```text
main            A---B
                    \
feature-about        C
                    
```

- `A` and `B` are commits on `main`.
- `feature-about` starts from commit `B`.
- Commit `C` exists only on `feature-about`. `main` does not see it.

> **Real-life analogy:** Think of a shared Word document. Instead of editing the original, you make a copy, make changes there, and only copy the good changes back when you are happy. A Git branch gives you that, without making a physical copy of every file.

### What is `HEAD`?

`HEAD` is a special pointer that tells Git **where you are working right now**. Usually it points to the current branch. When you switch branches, `HEAD` moves.

---

## 6. List branches

### Step 6.1 — See existing branches

**Aim:** Find out which branches exist and which one you are on.

```bash
git branch
```

| Part | Meaning |
|---|---|
| `git branch` | Lists all **local** branches |

**Expected output:**

```text
* main
```

- The `*` marks the branch you are currently on.
- Only `main` exists so far because we have not created any other branch.

<img width="681" height="190" alt="image" src="https://github.com/user-attachments/assets/a6ebe220-ee09-4234-9991-f4d32f8aa61e" />


---

## 7. Create a branch

### Step 7.1 — Create `feature-about`

**Aim:** Create a new branch for working on an About page.

```bash
git branch feature-about
git branch
```

| Command | Meaning |
|---|---|
| `git branch feature-about` | Creates a new branch called `feature-about` that starts at your current commit |
| `git branch` | Lists branches again so you can confirm the new branch exists |

**Expected output:**

```text
  feature-about
* main
```

> **Important:** Creating a branch does **not** move you onto it. The `*` is still next to `main`, so you are still working on `main`.

> **Branch naming tips:** Use lowercase letters and hyphens, no spaces. A name like `feature-about` tells everyone what the branch is for.

<img width="682" height="295" alt="image" src="https://github.com/user-attachments/assets/f87b85a1-72a9-493e-80b0-2b4c97161e71" />


---

## 8. Switch to a branch

### Step 8.1 — Move to `feature-about`

**Aim:** Change your working branch to `feature-about`.

```bash
git switch feature-about
git branch
```

| Command | Meaning |
|---|---|
| `git switch feature-about` | Moves `HEAD` to `feature-about`; your files now reflect that branch |
| `git branch` | Confirms the `*` moved |

**Expected output:**

```text
Switched to branch 'feature-about'
* feature-about
  main
```

> **Older Git versions:** If `git switch` says it is not a command, use `git checkout feature-about` instead. It does the same job.

<img width="832" height="327" alt="image" src="https://github.com/user-attachments/assets/d97c9575-9eab-423a-b1b7-5feda387e5db" />


---

## 9. Make a commit on `feature-about`

### Step 9.1 — Create a file on the feature branch

**Aim:** Add new work that exists only on this branch.

```bash
echo "<h1>About Us</h1>" > about.html
echo "<p>GIR Internship. Day-06, Git Branching.</p>" >> about.html
cat about.html
git status
```

| Command | Meaning |
|---|---|
| `echo "..." > about.html` | Creates `about.html` with the first line |
| `echo "..." >> about.html` | Appends a second line |
| `cat about.html` | Shows the file |
| `git status` | Shows `about.html` as untracked |

**Expected output:**

```text
<h1>About Us</h1>
<p>We are B.Tech students learning Git and DevOps.</p>
On branch feature-about
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        about.html

nothing added to commit but untracked files present (use "git add" to track)
```

Notice `On branch feature-about` at the top. Always read this line before you commit so you know where your commit will go.

<img width="813" height="81" alt="image" src="https://github.com/user-attachments/assets/449b5c25-9d60-4e08-a3e8-0280aff5f512" />

<img width="1140" height="467" alt="image" src="https://github.com/user-attachments/assets/812f0e03-c210-4b60-a851-3a91554e46e5" />



### Step 9.2 — Stage and commit

**Aim:** Save the new file as a commit on `feature-about`.

```bash
git add about.html
git commit -m "Add about page"
git log --oneline
```

| Command | Meaning |
|---|---|
| `git add about.html` | Stages the file |
| `git commit -m "Add about page"` | Saves the commit on the current branch |
| `git log --oneline` | Shows the history of the current branch |

**Expected output** (IDs will differ):

```text
[feature-about 9f8e7d6] Add about page
 1 file changed, 2 insertions(+)
 create mode 100644 about.html

9f8e7d6 (HEAD -> feature-about) Add about page
7c8d9e0 (main) Update README with practical description
3f2a1bc Add README file
```

Read the log carefully:

- `HEAD -> feature-about`: you are on `feature-about`, which has the newest commit.
- `(main)` is still at `7c8d9e0`, one commit behind. **`main` has not changed.**

> **Windows note:** A `LF will be replaced by CRLF` warning is harmless.

<img width="1442" height="520" alt="image" src="https://github.com/user-attachments/assets/ef277928-d845-4f64-9bfb-adcfa6c04994" />


---

## 10. See branch isolation in action

### Step 10.1 — Switch back to `main`

**Aim:** Prove that work on one branch does not appear on another.

```bash
git switch main
ls
git log --oneline
```

**Expected output:**

```text
Switched to branch 'main'
README.md
7c8d9e0 (HEAD -> main) Update README with practical description
3f2a1bc Add README file
```

**What just happened?**

- `about.html` has **disappeared** from your folder. Git has not deleted it; it simply changed your working directory to match `main`, which does not contain that file.
- `git log --oneline` shows only two commits because `main` does not know about the about-page commit.

### Step 10.2 — Switch back and see the file return

```bash
git switch feature-about
ls
```

**Expected output:**

```text
Switched to branch 'feature-about'
README.md  about.html
```

The file is back. Your work is safe inside the `feature-about` branch.

> **Warning — uncommitted changes:** Before switching branches, commit your work. If you have uncommitted changes that conflict with the target branch, Git refuses to switch and shows an error. (Git Stash, a way to set work aside temporarily, is covered in a later practical.)

<img width="1075" height="585" alt="image" src="https://github.com/user-attachments/assets/1bca1875-0e79-4bba-a8db-7fabbf0c29ca" />


---

## 11. Create and switch in one command

### Step 11.1 — Return to `main`

**Aim:** Start the second feature from the same starting point as the first.

```bash
git switch main
```

> **Why go back to `main` first?** A new branch starts from whichever commit you are on. We want `feature-contact` to start from `main`, not from `feature-about`.

### Step 11.2 — Create and switch with `-c`

**Aim:** Create `feature-contact` and move onto it in a single command.

```bash
git switch -c feature-contact
git branch
```

| Part | Meaning |
|---|---|
| `git switch -c feature-contact` | `-c` means **c**reate: makes the branch **and** switches to it |
| `git branch` | Confirms the new branch and current position |

**Expected output:**

```text
Switched to a new branch 'feature-contact'
  feature-about
* feature-contact
  main
```

This is the shortcut you will use most often. It is equal to running `git branch feature-contact` and `git switch feature-contact` one after another.

<img width="995" height="507" alt="image" src="https://github.com/user-attachments/assets/de154475-fcca-452d-bb83-93d0252401a9" />


### Step 11.3 — Create a file and commit on `feature-contact`

**Aim:** Add separate work on the second branch.

```bash
echo "<h1>Contact Us</h1>" > contact.html
echo "<p>Email: student@example.com</p>" >> contact.html
git add contact.html
git commit -m "Add contact page"
ls
```

| Command | Meaning |
|---|---|
| `echo ... > contact.html` and `>>` | Create the two-line file |
| `git add contact.html` | Stage it |
| `git commit -m "Add contact page"` | Commit on `feature-contact` |
| `ls` | Shows files visible on this branch |

**Expected output:**

```text
[feature-contact a1b2c3d] Add contact page
 1 file changed, 2 insertions(+)
 create mode 100644 contact.html
README.md  contact.html
```

Notice that `about.html` is **not** listed. This branch started from `main`, so it does not contain the about page. Each branch has its own work.

<img width="1502" height="540" alt="image" src="https://github.com/user-attachments/assets/17e9c655-4d4b-461b-8666-2177e4652804" />


### Step 11.4 — View all branches as a graph

**Aim:** See how the branches diverge from `main`.

```bash
git log --oneline --graph --decorate --all
```

**Expected output** (IDs will differ):

```text
* a1b2c3d (HEAD -> feature-contact) Add contact page
| * 9f8e7d6 (feature-about) Add about page
|/
* 7c8d9e0 (main) Update README with practical description
* 3f2a1bc Add README file
```

**How to read the graph:**

- The bottom two commits are shared history.
- At `7c8d9e0` (`main`) the history **splits** into two lines.
- One line carries the about page; the other carries the contact page.
- `main` stays at `7c8d9e0`. It has neither feature yet. We will combine them on Day 7.

```text
              feature-about    C (about page)
                              /
main        A --- B ---------+
                              \
              feature-contact  D (contact page)
```

<img width="916" height="265" alt="image" src="https://github.com/user-attachments/assets/d6786426-a7d6-4421-afb7-de889ced7473" />


### Step 11.5 — Final branch list

```bash
git branch
```

**Expected output:**

```text
  feature-about
* feature-contact
  main
```

<img width="845" height="260" alt="image" src="https://github.com/user-attachments/assets/1540d64b-5d45-467f-bdc7-b8e8ce703282" />


**Result:** Two feature branches were created from `main`. Each holds one commit that the other branches do not contain.

> **Do not delete these branches.** You need `main`, `feature-about` and `feature-contact` in their current state for Day 7.

---

## 12. Important concepts to remember

| Concept | Key point |
|---|---|
| Branch | An independent line of development; a lightweight pointer to a commit |
| `main` | The default, stable branch |
| `HEAD` | Pointer showing your current position (usually the current branch) |
| Feature branch | A branch created to build one feature or fix |
| `git branch` | Lists branches; with a name, creates one |
| `git switch <name>` | Moves to an existing branch |
| `git switch -c <name>` | Creates a new branch and moves to it |
| Isolation | Commits on one branch are invisible to other branches until merged |
| Divergence | When two branches each have commits the other lacks |

### Commands used today

| Command | Purpose |
|---|---|
| `git log` | Show full commit history |
| `git log --oneline` | Show short history |
| `git log --oneline --graph --decorate --all` | Show history of all branches as a graph |
| `git branch` | List local branches |
| `git branch --show-current` | Show only the current branch name |
| `git branch <name>` | Create a branch |
| `git switch <name>` | Switch to a branch |
| `git switch -c <name>` | Create and switch to a branch |



## Result

The commit history was explored using `git log` in three formats. Two feature branches, `feature-about` and `feature-contact`, were created from `main` using `git branch` and `git switch -c`. A separate file was committed on each branch, and switching between branches showed that each branch keeps its own work isolated. The graph confirmed that the branches diverge from the same commit on `main`.

---

