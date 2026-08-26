# Git Challenge Assignment Command Log

### Step 1: Forking and Cloning
```bash
git clone https://github.com
cd Recruitement-Git-Challenge-2026
```
* **Tree Impact:** Copies the remote repository tracking structures down into a fresh local directory layout.

### Step 2: Add and Commit Text File
```bash
echo "2026-08-27" > Dhruv.txt
git add Dhruv.txt
git commit -m "2026-08-27"
```
* **Tree Impact:** Records a permanent timeline milestone node extending directly off the main line root.

### Step 3 & 4: Branching and Roll Number File
```bash
git checkout -b Dhruv
echo "Brief description about myself." > AM.SC.U4CYS26018.md
```
* **Tree Impact:** Creates a separate active pointer label to separate parallel timeline modifications cleanly.

### Step 5: Recording Prior Hashes
```bash
git log --oneline main
echo "Commit Hash: e35f42a" >> AM.SC.U4CYS26018.md
git add AM.SC.U4CYS26018.md
git commit -m "Add student profile summary"
```
* **Tree Impact:** Appends a focused tracking update point to the branch without touching main branch data.

### Step 6: Merging Branches
```bash
git checkout main
git merge Dhruv
```
* **Tree Impact:** Rolls the primary branch reference pointer forward to encompass all feature updates seamlessly.

### Step 7: Editing Repository Overview
```bash
git add README.md
git commit -m "Update README.md"
```
* **Tree Impact:** Adds a structural node tracking text document adjustments onto the central tracking branch.

### Step 8: Action Simulation and Truncation
```bash
git add README.md
git commit -m "Add favorite dish"
git reset --hard HEAD~1
```
* **Tree Impact:** Erases a single commit node entirely and matches the state to the previous checkpoint.

### Step 9 & 10: Submission Documentation
```bash
git add commands.md
git commit -m "Add commands summary"
git push origin main
```
* **Tree Impact:** Transports all modern tracking states to synchronize the origin system hosted on GitHub.
