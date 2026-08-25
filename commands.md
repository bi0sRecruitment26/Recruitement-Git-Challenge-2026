NOTE: Please use preview in vscode for this md file as you may find it confusing due to no spaces between the previous desc and the next command.

## Git Commands Used

1. > git add vaibhava-krishna.txt; git commit vaibhava-krishna.txt -m "08-25-2026"

    First command adds the text file to the main branch and the second creates a commit with the date as the message. The second command registers the date when the commit was created.
2. > git branch vaibhava-krishna; git checkout vaibhava-krishna

    I used this command to create a branch with my name. Now the commit tree has two branches-main & vaibhava-krishna, finally put the HEAD(switched) to it.
3. > git add AM.SC.U4AIE26144.md

    Adds this markdown file to the repository.
4. > git log -n1

    Displays the recent commit logs and from this log I got the comit hash of the text file commit.
5. > git commit AM.SC.U4AIE26144.md; git merge vaibhava-krishna
    
    Creates a commit of the markdown file and the second one merges vaibhava-krishna branch with the main branch.
6. > git add README.md; git commit README.md
  
    Adds markdown file to the repository and creates a commit. Now there are two branches-main and vaibhava-krishna which are merged together and have 3 commits in total.
7. > git reset 33f60fc

    Resets the recent commit I've done while mentioning my favorite dish. It's commit hash: 33f60fc5f25db68b397175450a1b17508eae8891. Now the commit tree only has the last commit at commands.md.
