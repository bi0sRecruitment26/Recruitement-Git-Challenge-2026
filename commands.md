1. git clone
        The git clone command creates a local copy of an existing repository, initializing a new directory, downloading the full history of the repository.
        git clone <repository-url> [<directory>]

2. touch
        The touch command helps us create a new file in the terminal.
        touch <file-name>

3. nano
        The nano command is used to read and edit the files in the terminal itself.
        nano <file-name>


4. git add
        This command is used to stage a file or multiple files from the working directory into the staging area preparing specific files or modifications to be included in the next commit.
        This step allows you to selectively choose which changes to track, ensuring commits are logical and atomic units of work.
        git add <file-name>

5. git commit
        This command is used to record staged changes to the repository with a descriptive message.
        git commit -m <file-name>

6. git log
        This command is used to display commit history.

7. git branch
        Branches are used in git to create isolated workspaces that allow developers to work on new features, fix bugs, or experiment ideas without affecting the main stable codebase.
        git checkout -b <branch-name>   -> This method is used to create a new branch and switch to the newly created branch immediately.
        git branch <branch-name>   -> This method is used to create a new branch without switching to it.

8. git merge
        This command integrates the history of one or more branches into the current branch by finding their common ancestor and combining divergent changes.
        git merge <branch-name>

9. git reset
        The git reset command moves the current branch HEAD to a specified state, allowing you to undo commits, unstage changes, or discard local modifications.
        git reset [mode] [commit]
        [mode] can be 3 options,
        --soft
                Moves the HEAD pointer to the target commit but keeps all changes staged in the index.
                git reset --soft HEAD~1
        --mixed (default)
                Moves the HEAD pointer and unstage changes (moves them to the working directory).
                git reset --mixed HEAD~1    or    git reset HEAD~1
        --hard
                Moves the HEAD pointer and discards all changes in both the index and the working directory, restoring files to the state of the target commit.
                git reset --hard HEAD~1

10. git push
        The git push command uploads local commits to a remote repository, making changes available to collaborators.
        git push <remote-name> <branch-name>
