## Step 1
`git clone <repo_url>` to clone the repo from github to the local computer
Doesn't affect the git tree

## Step 2
`git add -all` to add all the changed files to the staging area
Every change is added to the staging area ready to be commited

`git commit -m <commit_message>` to commit the changes to the local git repo, and -m to specify a commit message
This creates a new commit and adds it to the git history. With both the HEAD and main pointing to the new commit.

## Step 3
`git switch -c <branch_name>` to create a new branch and switch to it
This creates a new branch with a given label and moves HEAD to point to that label

## Step 4
`git switch <branch_name>` can also be used to switch to a specific branch
This time it simply moves HEAD to point to the specifed branch

## Step 5
`git log` to view the commit history of the repo. From there we can find the commit hash
Like before `git add -all` and `git commit -m <message>` to add and commit the change

## Step 6
After switching to the main branch with `git switch main` we can merge the changes from the branch we created earlier with `git merge <branch_name>`
This creates a new merge commit that contains all changes we introduced with that branch. This new merge commit has two parents, it points to both the last commit of main and the branch that was merged

## Step 7
Similiar to previous steps
`git add -all` and `git commit -m`

## Step 8
`git reset --hard` to discard all unstaged changes and revert to the last commit
This is a very destructive action as it discards all staged and unstaged changes.
As no commit hash was provided it does not move HEAD and simply discards all changes and restores all files to the last commit or where HEAD is pointing to
