# Day 5 — Git Fundamentals: Setup, Repository and Commits

**Contents**

| S. No. | Topic |
|:---:|---|
| 1 | Practical Overview |
| 2 | Learning Objectives |
| 3 | What is Version Control and Git? |
| 4 | Prerequisites |
| 5 | Git Configuration |
| 6 | Create a Project Directory |
| 7 | Initialize a Repository |
| 8 | Understand Git Architecture |
| 9 | File Tracking |
| 10 | Commit Changes |
| 11 | Quick Revision |
---

# Git Fundamentals (Part 1)

## 1. Practical overview

| Item | Details |
|---|---|
| Day | 5 |
| Topic | Git setup, repository creation, staging and committing |
| Operating system | Windows |
| Terminal | Git Bash |
| Skill level | Beginner |
| Project folder used in this practical | `git-practice` |
| Objective | Create a local Git repository and save two commits with meaningful messages |
| Expected outcome | A repository containing a `README.md` file with two commits, and a clean `git status` |


> **Important — `main` vs `master`:** Older versions of Git name the first branch `master`; newer setups use `main`. In Step 5.4 we set the default to `main`. Wherever this guide shows `main`, use the branch name that **your** `git status` shows.

## 2. Learning objectives

After completing this practical, you will be able to:

- Explain what version control and Git are.
- Check the Git installation and configure your name and email.
- Create a folder and open it from Git Bash using `mkdir`, `cd` and `pwd`.
- Initialize a repository with `git init` and explain the `.git` directory.
- Explain the Working Directory, Staging Area, Local Repository and Remote Repository.
- Distinguish between **untracked**, **modified** and **staged** files.
- Stage files with `git add`.
- Save snapshots with `git commit -m`.
- Compare changes using `git diff`.

---

## 3. What is version control and Git?

**Version control** is a system that records changes to files over time so you can go back to earlier versions, compare changes and work with other people without overwriting each other's work.

Without version control, people create copies like `report_final.docx`, `report_final_v2.docx` and `report_final_REALLY_final.docx`. This quickly becomes confusing.

**Git** is a free, open-source, distributed version control system. *Distributed* means that every developer has a complete copy of the project history on their own computer.

| Term | Simple meaning |
|---|---|
| Repository (repo) | A project folder whose history is tracked by Git |
| Commit | A saved snapshot of your project at one moment, with a message |
| Branch | A separate line of work (covered on Day 6) |
| Remote | A copy of the repository stored on a server such as GitHub |
| GitHub | A website that hosts Git repositories online |

> **Git vs GitHub:** Git is the tool installed on your computer. GitHub is an online service that stores Git repositories. You can use Git without GitHub.

---

## 4. Prerequisites

You need three things before starting.

### 4.1 Git installed

Open **Git Bash** (explained below) and run:

```bash
git --version
```

If you see a version number, Git is installed. If you see `command not found`, download **Git for Windows** from <https://git-scm.com/download/win> and install it. The default options in the installer are fine for this practical.

### 4.2 Git Bash

**Git Bash** is a terminal that comes with Git for Windows. It lets you use Linux-style commands (`ls`, `pwd`, `mkdir`, `cat`) on Windows.

To open it:

1. Click the **Start** menu.
2. Type **Git Bash**.
3. Press **Enter**.

### 4.3 GitHub account

Create a free account at <https://github.com> if you do not already have one. We will connect to GitHub in a later practical, but use the same email address you plan to use there.

**Prerequisite checklist**

| Requirement | How to check |
|---|---|
| Git installed | `git --version` shows a version |
| Git Bash opens | You see a terminal window with a `$` prompt |
| GitHub account | You can sign in at github.com |

---

## 5. Git configuration

Git attaches your **name** and **email** to every commit you make. You must set them once on your computer.

### Step 5.1 — Check the Git version

**Aim:** Confirm Git is installed and note its version.

```bash
git --version
```

| Part | Meaning |
|---|---|
| `git` | Runs the Git program |
| `--version` | Asks Git to print its version number |

**Expected output** (your version number may differ):

```text
git version 2.47.1.windows.1
```
<img width="477" height="152" alt="image" src="https://github.com/user-attachments/assets/8aeb3ee1-c730-4531-bcde-110d089b4620" />

### Step 5.2 — Set your name and email

**Aim:** Tell Git who you are so your commits are labelled correctly.

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Replace `Your Name` and `your-email@example.com` with your real name and the email you use for GitHub. Keep the quotation marks around the name.

| Part | Meaning |
|---|---|
| `git config` | Reads or changes Git settings |
| `--global` | Applies the setting to **all** repositories for your Windows user |
| `user.name` | The setting that stores your name |
| `user.email` | The setting that stores your email |

**Expected behavior:** Git prints nothing when the command succeeds. No message means no error.

<img width="866" height="247" alt="image" src="https://github.com/user-attachments/assets/bfa55585-9df2-408b-9966-70a0bfa398fa" />


### Step 5.3 — Understand configuration levels

| Level | Option | Applies to | Stored in |
|---|---|---|---|
| System | `--system` | Every user on the computer | Git installation folder |
| Global | `--global` | All repositories of your user account | `C:\Users\YourName\.gitconfig` |
| Local | `--local` (default inside a repo) | Only the current repository | `.git/config` inside the repo |

A local setting overrides a global one, and a global setting overrides a system one.

### Step 5.4 — Set the default branch name to `main`

**Aim:** Make new repositories start with a branch called `main`.

```bash
git config --global init.defaultBranch main
```

| Part | Meaning |
|---|---|
| `init.defaultBranch` | The name Git gives the first branch when you run `git init` |
| `main` | The branch name we want |

> **Note:** If you skip this step, an older Git may create a branch called `master`. Both names work exactly the same way. Just use whichever name appears in your own repository.

<img width="635" height="175" alt="image" src="https://github.com/user-attachments/assets/0c5bb587-d98a-4860-bed7-a75a494d3af6" />


### Step 5.5 — View your configuration

**Aim:** Verify that your settings were saved.

```bash
git config --global --list
```

| Part | Meaning |
|---|---|
| `--list` | Shows every setting found at the chosen level |
| `--global` | Limits the list to global settings |

**Expected output** (extra lines may appear on your computer):

```text
user.name=Your Name
user.email=your-email@example.com
init.defaultbranch=main
```

<img width="532" height="197" alt="image" src="https://github.com/user-attachments/assets/c6b75d6f-250e-431f-b378-c1767b4fbc96" />


**Result:** Git is configured with your identity and default branch name.

---

## 6. Create a project directory

### Step 6.1 — Create the folder and move into it

**Aim:** Create a new folder for the practical and make it the current working folder.

```bash
cd ~
mkdir git-practice
cd git-practice
pwd
```

| Command | Meaning |
|---|---|
| `cd ~` | Moves to your home folder (`C:\Users\YourName`) so we all start from the same place |
| `mkdir git-practice` | **M**a**k**e a new **dir**ectory (folder) named `git-practice` |
| `cd git-practice` | **C**hange **d**irectory into the new folder |
| `pwd` | **P**rint **w**orking **d**irectory: shows the full path of where you are now |

**Expected output** of `pwd`:

```text
/c/Users/YourName/git-practice
```

> **Reading the path:** Git Bash writes `C:` as `/c/`. So `/c/Users/YourName/git-practice` means `C:\Users\YourName\git-practice`.

> **Tip:** Do not create this folder inside another Git repository or inside a folder you have already used with `git init`. A repository inside a repository causes confusion.

<img width="615" height="267" alt="image" src="https://github.com/user-attachments/assets/39b944e3-36a5-4397-8311-9be8169e5fc6" />


<img width="472" height="133" alt="image" src="https://github.com/user-attachments/assets/8b29d23b-30eb-4bd3-b662-3803f8b896eb" />


**Result:** The empty folder `git-practice` exists and you are inside it.

---

## 7. Initialize a repository

### Step 7.1 — Check that this is not yet a repository

**Aim:** See what Git says about a folder that is not a repository.

```bash
git status
```

**Expected output:**

```text
fatal: not a git repository (or any of the parent directories): .git
```

This message is correct. Git is telling us that nobody has asked it to track this folder yet.

<img width="843" height="141" alt="image" src="https://github.com/user-attachments/assets/38848c98-f4de-4d03-8e68-c2b6cd8949c3" />



### Step 7.2 — Initialize the repository

**Aim:** Turn the folder into a Git repository.

```bash
git init
```

| Part | Meaning |
|---|---|
| `git init` | Creates a hidden `.git` folder inside the current folder and starts tracking it |

**Expected output:**

```text
Initialized empty Git repository in C:/Users/YourName/git-practice/.git/
```

<img width="907" height="160" alt="image" src="https://github.com/user-attachments/assets/d2f5abd4-ca7e-41d6-afa2-4586aeb97c6b" />


### Step 7.3 — Check the repository status

**Aim:** Confirm that the repository exists and see which branch you are on.

```bash
git status
```

| Command | Meaning |
|---|---|
| `git status` | Shows the current branch and the state of your files |

**Expected output:**

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

Look at the first line. It says `On branch main` (or `On branch master`). **Remember this name**; it is your branch name for the whole practical series.

> **Tip:** You can also check your current branch at any time with `git branch --show-current`.

<img width="841" height="233" alt="image" src="https://github.com/user-attachments/assets/e5435a5b-f8ae-4b26-8cdc-2907879dff7b" />


### Step 7.4 — Look inside the `.git` directory

**Aim:** See what `git init` created.

```bash
ls -a
ls .git
```

| Command | Meaning |
|---|---|
| `ls` | Lists files and folders |
| `-a` | Shows **a**ll items, including hidden ones that start with a dot |
| `ls .git` | Lists the contents of the `.git` folder |

**Expected output:**

```text
$ ls -a
./  ../  .git/

$ ls .git
HEAD  config  description  hooks/  info/  objects/  refs/
```

**What is the `.git` directory?**

The `.git` folder is the **brain of your repository**. It stores the complete history, all commits, branches and settings. Your project files outside this folder are just the current copy you work on.

| Item inside `.git` | Purpose |
|---|---|
| `HEAD` | Points to the branch (or commit) you are currently on |
| `config` | Settings for this repository only (the *local* configuration) |
| `description` | Used by some Git tools to name the repository |
| `hooks/` | Optional scripts that run automatically at certain Git events |
| `info/` | Extra repository information, such as local ignore rules |
| `objects/` | The database where Git stores your files and commits |
| `refs/` | Pointers to branches and tags |

> **Warning:** Never delete or manually edit the `.git` folder. If you delete it, the folder stops being a repository and **all history is lost**. Your files would remain, but without any version history.

<img width="785" height="267" alt="image" src="https://github.com/user-attachments/assets/ee373dce-0aae-4217-b048-30dbf29d4047" />


**Result:** An empty Git repository was created in `git-practice`.

---

## 8. Understand Git architecture

Git moves your work through **four areas**. Understanding them makes every Git command easier to learn.

| Area | Where it is | What it holds |
|---|---|---|
| **Working Directory** | Your normal project folder | The files you see and edit |
| **Staging Area** (also called the *index*) | Inside `.git` | A list of changes you have chosen to include in the next commit |
| **Local Repository** | The `.git` folder | All saved commits (your project history) |
| **Remote Repository** | A server, for example GitHub | A shared copy of the repository |

### Simple workflow diagram

```text
 WORKING DIRECTORY      STAGING AREA         LOCAL REPOSITORY       REMOTE REPOSITORY
  (your files)          (ready to save)       (.git history)            (GitHub)
        |                    |                     |                       |
        |---- git add ------>|                     |                       |
        |                    |--- git commit ----->|                       |
        |                    |                     |------ git push ------>|
        |                                          |                       |
        |<--------------- git pull / git fetch ----------------------------|
```

> **Today we work with the first three areas.** Pushing to and pulling from the remote repository will be covered in a later practical.

### A real-life analogy: sending a parcel

| Git area | Parcel analogy |
|---|---|
| Working Directory | Items lying on your table |
| Staging Area | Items you have placed in the box |
| Commit | Sealing the box and writing a label on it |
| Local Repository | Your record of every box you have sealed |
| Push | Posting the box to someone else |

You choose exactly what goes into each box. That is why Git has a separate staging area: it lets you build clean, focused commits.

---

## 9. File tracking

### Step 9.1 — Create a `README.md` file

**Aim:** Create the first file of the project.

```bash
echo "# Git Practice" > README.md
echo "This repository is created to learn Git fundamentals." >> README.md
cat README.md
```

| Command | Meaning |
|---|---|
| `echo "text"` | Prints the text |
| `>` | Sends the output into a file. It **creates** the file or **overwrites** it if it already exists |
| `>>` | **Appends** the output to the end of a file without removing existing content |
| `cat README.md` | Displays the contents of the file |

> **Why `README.md`?** A README file is the first thing people read in a project. The `.md` extension means it is written in **Markdown**, which GitHub displays nicely.

**Expected output:**

```text
# Git Practice
This repository is created to learn Git fundamentals.
```
<img width="1000" height="312" alt="image" src="https://github.com/user-attachments/assets/3adeebd8-f8f4-45c1-922a-ccc423320d11" />


### Step 9.2 — Check for untracked files

**Aim:** See how Git treats a brand-new file.

```bash
git status
```

**Expected output:**

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

Git sees `README.md` but it is listed as **untracked**: Git knows the file is there, but it is not recording its history yet.

<img width="965" height="357" alt="image" src="https://github.com/user-attachments/assets/9effce48-a8bc-42e4-967d-d57369525e22" />


### Step 9.3 — Stage the file

**Aim:** Move the file into the staging area.

```bash
git add README.md
```

| Part | Meaning |
|---|---|
| `git add` | Adds changes to the staging area |
| `README.md` | The file we want to stage |

> **Possible message on Windows:** You may see
> `warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it`.
> This is only a line-ending notice because Windows and Linux end lines differently. It is harmless; continue with the practical.

> **Useful variations:**
> `git add file1 file2` stages several named files.
> `git add .` stages **all** new and changed files in the current folder.

<img width="1246" height="180" alt="image" src="https://github.com/user-attachments/assets/ff24772a-809b-46b0-9312-10eaa9f3e17b" />


### Step 9.4 — Verify that the file is staged

**Aim:** Confirm Git has moved the file into the staging area.

```bash
git status
```

**Expected output:**

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md

```

The file is now under **Changes to be committed**. It is staged and ready for the next commit.

<img width="722" height="292" alt="image" src="https://github.com/user-attachments/assets/d6535b72-96e3-4947-b24d-bc4670e4a5b4" />


### Tracked vs untracked files

| State | Meaning | How it appears in `git status` |
|---|---|---|
| **Untracked** | A new file Git has never recorded | Listed under *Untracked files* |
| **Tracked** | A file Git already knows about (it is in the last commit or is staged) | Not listed unless changed |
| **Modified** | A tracked file that you changed but have not staged | Listed under *Changes not staged for commit* |
| **Staged** | A change you have added with `git add` | Listed under *Changes to be committed* |
| **Committed** | A change safely saved in the repository | Listed as *working tree clean* |

**File life cycle:**

```text
Untracked --git add--> Staged --git commit--> Committed
                                                  |
                                           (edit the file)
                                                  v
                          Staged <--git add-- Modified
```

**Result:** `README.md` is staged and ready to be committed.

---

## 10. Commit changes

### What is a commit?

A **commit** is a permanent snapshot of the files in your staging area at one point in time. Each commit has:

- A unique **ID** (a long code called a *hash*, for example `3f2a1bc...`).
- The **author's** name and email.
- The **date and time**.
- A **message** describing what changed.
- A link to the **previous commit**, which creates the project history.

> **Writing good commit messages:** Keep them short and meaningful, for example `Add README file`. Avoid messages like `update` or `changes`.

### Step 10.1 — Make the first commit

**Aim:** Save the staged `README.md` in the repository history.

```bash
git commit -m "Add README file"
```

| Part | Meaning |
|---|---|
| `git commit` | Saves the staged changes as a commit |
| `-m` | Lets you write the commit **m**essage directly in the command |
| `"Add README file"` | The message describing this commit |

**Expected output** (the code after the branch name will differ):

```text
[main (root-commit) 3f2a1bc] Add README file
 1 file changed, 2 insertions(+)
 create mode 100644 README.md
```

> **"root-commit"** means this is the very first commit in the repository.

> **If you forget `-m`:** Git opens a text editor (usually **vim**) and the terminal looks stuck. To leave without saving, press **Esc**, type `:q!` and press **Enter**. Then repeat the command with `-m`.

<img width="662" height="205" alt="image" src="https://github.com/user-attachments/assets/9cefd813-1db3-4419-aa66-849ce4477429" />


### Step 10.2 — Check the status after committing

**Aim:** Confirm everything is saved.

```bash
git status
```

**Expected output:**

```text
On branch main
nothing to commit, working tree clean
```

**Working tree clean** means your working directory matches the last commit. There are no unsaved changes.

<img width="582" height="163" alt="image" src="https://github.com/user-attachments/assets/d14e92b7-c110-45be-b383-99590ed284ba" />


### Step 10.3 — Modify the file

**Aim:** Make a change to a tracked file.

```bash
echo "Day 5 practical: learning init, add and commit." >> README.md
cat README.md
git status
```

| Command | Meaning |
|---|---|
| `>>` | Appends a new line at the end of the file |
| `cat README.md` | Shows the new content of the file |
| `git status` | Shows that Git has noticed the change |

**Expected output:**

```text
# Git Practice
This repository is created to learn Git fundamentals.
Day 5 practical: learning init, add and commit.

On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
```

This time the file is **modified** (not untracked), because Git already tracks it.

<img width="994" height="382" alt="image" src="https://github.com/user-attachments/assets/436ec305-0616-475c-8422-efc0bba5c0ea" />


### Step 10.4 — See exactly what changed with `git diff`

**Aim:** Review the change before you stage it.

```bash
git diff
```

| Part | Meaning |
|---|---|
| `git diff` | Shows the differences between your working directory and the staging area (your **unstaged** changes) |

**Expected output** (the `index` code will differ):

```text
diff --git a/README.md b/README.md
index 1a2b3c4..5d6e7f8 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,3 @@
 # Git Practice
 This repository is created to learn Git fundamentals.
+Day 5 practical: learning init, add and commit.
```

**How to read it:**

| Symbol | Meaning |
|---|---|
| `---` / `+++` | The old version (`a/`) and the new version (`b/`) of the file |
| `@@ -1,2 +1,3 @@` | The old file had 2 lines in this block; the new one has 3 |
| Line starting with `+` (green) | A line that was **added** |
| Line starting with `-` (red) | A line that was **removed** (none here) |
| Line starting with a space | Unchanged context line |

> **If the terminal seems stuck:** Git Bash shows long output in a viewer called `less`. Press **q** to quit and return to the prompt.

<img width="1255" height="393" alt="image" src="https://github.com/user-attachments/assets/43d29d71-89ce-4a41-a9c7-c39a901c6549" />


### Step 10.5 — Stage the modification

**Aim:** Add the modified file to the staging area.

```bash
git add README.md
git status
git diff --staged
```

| Command | Meaning |
|---|---|
| `git add README.md` | Stages the new change |
| `git status` | Now shows the file under *Changes to be committed* |
| `git diff --staged` | Shows the differences between the **staging area** and the last commit |

> **`git diff` vs `git diff --staged`:** After you run `git add`, plain `git diff` shows nothing because the change is no longer "unstaged". Use `--staged` to review what the next commit will contain.

**Expected output of `git status`:**

```text
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   README.md

```

<img width="1253" height="561" alt="image" src="https://github.com/user-attachments/assets/50ffe4cf-1c70-48d8-83e8-2b5b948ea002" />


### Step 10.6 — Commit the modification

**Aim:** Save the second snapshot.

```bash
git commit -m "Update README with practical description"
```

**Expected output:**

```text
[main 7c8d9e0] Update README with practical description
 1 file changed, 1 insertion(+)
```

Notice there is no `(root-commit)` this time, because this commit has a parent: the first commit.

<img width="783" height="180" alt="image" src="https://github.com/user-attachments/assets/8159d084-3025-404c-8206-c0d6cabb8a63" />


### Step 10.7 — Verify your commits

**Aim:** Confirm both commits exist in the history.

```bash
git log --oneline
```

| Part | Meaning |
|---|---|
| `git log` | Shows the commit history, newest first |
| `--oneline` | Shows each commit on a single short line |

**Expected output:**

```text
7c8d9e0 (HEAD -> main) Update README with practical description
3f2a1bc Add README file
```

> We will study `git log` in detail at the start of Day 6.

<img width="825" height="210" alt="image" src="https://github.com/user-attachments/assets/61337e97-0132-41f5-aede-65c839403e3b" />


**Result:** The repository `git-practice` contains `README.md` with two commits, and the working tree is clean.

---

## 11. Important concepts to remember

| Concept | Key point |
|---|---|
| Repository | A project folder tracked by Git, with history stored in `.git` |
| `.git` folder | Contains the entire history; never delete it |
| Working Directory | The files you edit |
| Staging Area | Where you prepare changes for the next commit |
| Local Repository | Where commits are stored on your computer |
| Remote Repository | A copy stored on a server such as GitHub |
| Untracked file | New file Git does not yet record |
| Staged file | Change added using `git add` |
| Commit | A permanent snapshot with an ID, author, date and message |
| `git diff` | Shows unstaged changes |
| `git diff --staged` | Shows staged changes |
| `main` / `master` | Name of the default branch; use the one your repo shows |

### Commands used today

| Command | Purpose |
|---|---|
| `git --version` | Show the installed Git version |
| `git config --global user.name "..."` | Set your name |
| `git config --global user.email "..."` | Set your email |
| `git config --global init.defaultBranch main` | Make `main` the default branch name |
| `git config --global --list` | View global settings |
| `mkdir`, `cd`, `pwd` | Create, enter and show a folder |
| `git init` | Create a new repository |
| `git status` | Show the state of files and branch |
| `git add <file>` | Stage a file |
| `git commit -m "message"` | Save staged changes as a commit |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git log --oneline` | Show short commit history |


## Result

A Git repository named `git-practice` was created on Windows using Git Bash. Git was configured with a user name, email and default branch. `README.md` was created, tracked, staged and committed, then modified, reviewed with `git diff`, and committed again. The repository now holds two commits and a clean working tree.

---

