1. git clone: Copies the remote repo to local. Creates local main tracking origin/main.

2. git add: Moves changes from working directory to the staging area.

3. git commit: Saves staged changes. Main moves forward by one commit.

4. git rev-parse main: Retrieves the full commit hash of the latest commit on your main branch.

5. git checkout -b: Creates and switches to a branch. New branch pointer created at current commit; HEAD moves to it.

6. git merge: Integrates branches. Main fast-forwards to point to the new branch's latest commit.

7. git reset --hard HEAD~1: Undoes the last commit and discards working directory changes. Main pointer moves back one step, abandoning the most recent commit.
 
