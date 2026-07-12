1. git clone <URL From github>

git clone retrieves a repository from github from the url that you give it, 
loading it onto our local machine. The git tree will be however it was in the
remote repo, showing us all commits done to it by others before us too

2. touch <filename> and nano <filename>

touch creates a file and nano is a text editor that allows us to write to and
modify files, which I used to follow the instructions

3. git add <filename>

Adds files that have been changed to the staging area, which means that file
will be modified when commiting. Unstaged files will not be affected when 
commiting, thus we have to execute this command before commiting. This does 
not affect the git tree as nothing has been recorded yet, just being prepared
to move

4. git commit -m "<Message>"

git commit is used to finalise the changes made to files in the staging area,
and acts as a savepoint that we can come back to later. The -m flag is used
to add a message to the commit, so we can understand what the commit was for
later on when we come back to it. The git tree expands along the current branch

5. git log

git log is used to see the commit history, along with all the information 
like time and day of commit, author, author's emailthe commit message, 
and most importantly for the instructions given, the commit hash, 
which is a unique identifier for a commit that no other commit has and can 
be used to refer to the commit in other commands. It does not affect the
git tree, only provides information

6. git branch <branchName>

This is used to create a branch, or what can be explained as a copy of everything
in our current branch, but in parallel to it, ie any changes to our new branch
will not show up on the copied branch and vice versa. This can be used to 
implement new features we dont want intefering with the copied, usually main
branch. The git tree will look like it's split at whichever commit we branched
at, with 2 different branches, or lines of commits

6. git merge <sideBranch>

This merges, or brings together 2 branches into a single branch, unifying 
the branches. The <sideBranch> will be merged into the current branch
we are in, or to the HEAD. the git tree will have a new commit joining
both parallel branches together, having 2 parents.It will look like it 
split off at the branch start and joined back when we merged

7. git reset <mode> <Destination>

Goes back to the <Destination> commit, removing all the changes made in 
any ancestor commits of the <Destination> commit. However, the severity
of removal depends on the mode, --soft, --mixed, and --hard. 

--soft still keeps all changes in ancestor commits staged, ready to commit 
back whenever

--mixed keeps all the changes, but unstages them and you have to manually stage
any specific changes to commit back, this is the default and the one i used

--hard deletes all commits and changes of ancesor commits, removing them completely
from the local machine and no way to retrieve or commit back

The git tree will have all ancestor commits till <Destination> removed, but
all tree structures above <Destination> will remain same

8. git push <GithubURL> <branch>

This pushes the branch of our choice to the remote github repository that
exists at that URL and makes it available at the remote server. If we want to
just push it to the repository we cloned, we can use the alias origin, 
which references the github url we cloned from Thus we use the command
           git push origin main 
and complete our task 

