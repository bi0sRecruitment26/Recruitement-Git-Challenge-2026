
### 1. cd

**Use:**  
**cd** means "change directory". It is used to move from one folder to another in the terminal.

**Example:**

```bash
cd Recruitement-Git-Challenge-2026
```

---
### 2. git clone

**Use:**  
**git clone** creates a local copy of an existing Git repository. 
It downloads the repository files, commit history, branches and Git configuration needed to work with the remote repository.

**Example:**

```bash
git clone <repository-url>
```

---
### 3. git status

**Use:**  
Shows the current state of the working directory and staging area. It tells me:

- which branch I am on
- which files are modified
- which files are untracked
- which changes are staged for commit (staged - not yet committed, like queued)

---
### 4. git log

**Use:**  
Displays the commit history of the current branch. It allows me to see commit hashes, authors, dates and commit messages.

---

### 5. git branch

**Use:**  
Lists the local branches. The * shows the branch I am currently using.

It can also be used to create a new branch:

```bash
git branch AdwaithShiva
```

---

### 6. git switch

**Use:**  
Changes the currently active branch.

**Example:**

```bash
git switch AdwaithShiva
```
 ---
 
### 7. nano

**Use:**  
nano opens the text editor. I used it to create and edit files such as .txt , .md
(creates if file doesnt exist and opens the text editor
if the file exists opens the text editor)

**Example:**

```bash
nano AdwaithShiva.txt
```

---

### 8. cat

**Use:**  
Displays the contents of a file directly in the terminal.

**Example:**

```bash
cat AdwaithShiva.txt
```

---

### 9. git add

**Use:**  
Moves changes from the working directory into the staging area. This tells Git which changes I want to include in the next commit.

**Example:**

```bash
git add README.md
```

---

### 10. git commit

**Use:**  
Creates a permanent snapshot of the staged changes in the Git history.

**Example:**

```bash
git commit -m "Added my name to README.md"
```

The `-m` option specifies the commit message.

**NOTE**
We can simply use git commit to commit all the staged changes
But if we want a specific message (title of some kind) in the log for what the commit was we use the -m
---

### 11. git config

**Use:**  
Sets Git configuration values such as the name and email that Git records in commits.

**Example:**

```bash
git config --global user.name "Adwaith Shiva"
git config --global user.email "shiva4clg@gmail.com"
```

`--global` means the setting applies to Git repositories for my user account rather than only the current repository.

---
### 12. git diff

**Use:**  
Shows the differences between the current file and the version known to Git.
It is useful for checking exactly what I changed before staging or committing it.
shows + and highlights new things written into files

---

### 13. git merge

**Use:**  
Combines the history of one branch into another branch.

**Example:**

```bash
git switch main
git merge AdwaithShiva
```

Note 
- Switch to the branch to which you want the other branch's history copied
- It doesn't delete the other branch

---

### 14. git reset

**Use:**  
git reset moves the current branch **HEAD** to another commit. Depending on the option used, it can also affect the staging area and working directory.

I used:

```bash
git reset HEAD~1
```

HEAD~1 means the commit immediately before the current HEAD.

The default reset mode is --mixed. Therefore, my commit was removed from the current branch history, but the file changes were kept in my working directory and unstaged.

---

### 15. git reset --hard

**Use:**  
**git reset --hard** moves **HEAD** to the specified commit and also makes the staging area and working directory match that commit.

For example:

```bash
git reset --hard HEAD~1
```

This can remove uncommitted changes from the working directory, so it should be used carefully.


---
## Git's three main areas

Working Directory
 -->  git add -->
Staging Area
 --> git commit --> 
Repository / Commit History

**NOTE**
before git add - file is untracked
after git add - it is staged
then once committed - it is saved


---
