Basic Setup Commands
mkdir learning-git

Creates a new directory named learning-git.

cd learning-git

Moves into the learning-git directory.

ls

Lists files and folders in the current directory.

clear

Clears the terminal screen.

Git Initialization
git init

Initializes a new Git repository inside the current directory.

File Operations
touch hello.txt

Creates an empty file named hello.txt.

touch nibba.txt nibbi.txt

Creates multiple files at once.

rm hello.txt

Deletes the file hello.txt.

rm nibba.txt

Deletes the file nibba.txt.

Git Status
git status

Shows the current status of the repository:

Changes

Staged files

Untracked files

Current branch

Staging Files
git add nibba.txt nibbi.txt

Stages the specified files.

git rm --cached nibba.txt

Removes nibba.txt from the staging area (file remains on disk).

git add nibba.txt

Stages nibba.txt.

git add nibbi.txt

Stages nibbi.txt.

git add .

Stages all new and modified files.

Committing Changes
git commit -m "shadi"

Commits staged changes with the message "shadi".

git commit -m "sanskari"

Commits staged changes with the message "sanskari".

git commit -m "hello"

Commits staged changes with the message "hello".

git commit

Opens the editor to write a commit message.

Editing Files
vim nibbi.txt

Opens nibbi.txt in the Vim editor.

vim nibba.txt

Opens nibba.txt in Vim.

Git Log Commands
git log

Shows complete commit history.

git log --oneline

Shows compressed (one-line per commit) commit history.

Branching
git branch

Shows all local branches.

git checkout -b dk

Creates and switches to a new branch dk.

git checkout -b dk2

Creates and switches to a new branch dk2.

git checkout main

Switches to the main branch.

git checkout dk

Switches to the dk branch.

git switch dk2

Switches to branch dk2 (newer alternative to checkout).

git switch main

Switches to branch main.

File Restore
git restore nibba.txt

Restores nibba.txt from the last commit (if deleted or changed).

Extra File Creation
touch nibbu.txt

Creates nibbu.txt file.

touch tibbu.txt

Creates tibbu.txt file.

Example Commits for These Files
git add nibbu.txt

Stages nibbu.txt.

git commit -m "adding nibbu"

Commits nibbu.txt with message.

git commit -m "tibbu"

Commits staged changes with message "tibbu".
