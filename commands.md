>>>>git clone
To clone into git,first we have to copy url from github for that click code button in github
After getting url take git bash and give command: git clone <url>
by this  an local respo is created on your device

>>>>cat
as in Linux you can create an file using cat in the respo

>>>>git add
to add any file to respo we need to use git add command
if there is lot of file and need to add all of them then we can give: git add .
if we have only an single file then give: git add <filenmae>

>>>>git commit
after add we should give git command so we can permanently add to respo
syntax:git commit -m "massage"

>>difference between git add and git commit: git add is like something temporary while git commit is permanently adding to respo

>>> git branch
we can create an branch in git using command: git branch <branch name>
if we need to view all the the branch then give command : git branch
if you need to move from one branch to other : git checkout <branchname>

>>>>>commit hash
its an unique one ,basically an string which is unique for each commit
it can be read by giving command: git log
         where we can see all data of commit details along with commit hash

>>>>merge
we can merge an branch with other
to merge an branch to other we should first go to the main branch (to which we should merge) then give command:
git merge <branch name>   , then the branch get merged with the main

>>>>situation after editing any file
after editing any file in respo we should alway add it again and commit it again

note:usefull stuffs
  . git status
           help us to see current situation after editing any file we can use this command to check whether it get commited or not

>>>>git restore
if we made changes in file but didint added or commited then we can easily undo the changes within the git with help git restore
command: git restore <filename>



