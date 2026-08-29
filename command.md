git has several commands , each having it's own use & application
i'll start to explain from the very start, first fork the recruitement git, from the github , then copy the url of the repository 
git clone https://github.com/C-a-s-H/Recruitement-Git-Challenge-2026.git
git clone , clears a clone of the repository in your local device basically importing all the documents/text in the repo online to your computer folder 
git log , just as the word log suggests like history or digital diary, it show's you the history of all the previous commits in reverse order
git has a two step saving process , simple commit doesn't do it , you'll have to add all the elements added to your local repo to git & only then you can commit it or in other words save it 
git commit , in simple terms it's like pressing the save button or just like saving your game progress
git commit -m "", this is the whole syntax , m is nothing but intialling message its like a representation, you name the commit , git commit -m "saved repo" , so when you use git log you'll "saved repo" 
git add . , adds all the changes made to the git to be commited 
 git reset --hard HEAD~1 , git reset resets the changes made in the file , there are two types of resets , hard & soft , hard reset , resets both from your local repo & even from remote/ git , whereas soft reset only removes/ resets it from git, while keeping your local repo untouched
 git checkout , first we need to understand that, there are two work spaces, ie main & branch , checkout switches in between branchs & main , main is like the trunk of the tree. A branch grows out of the trunk. if we cut off a branch, the trunk lives. if we cut the trunk ie accidentally delete the main branch, the branch can be planted in the dirt to grow a whole new trunk , ie the branch can be used to recover the main , so git checkout is used to switch in between the main & branch of the repo
 