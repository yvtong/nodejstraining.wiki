************
Git commands
************
pull changes:
git pull

check current branch:
git branch

create new branch:
git branch <branchname>

move to branch:
git checkout <branchname>

revert file:
git checkout <filename>

show status:
git status

show file changes:
git diff <filename>

show commit changes:
git show <commit_id>

show log:
git log

add a file to staging:
git add <filename>

make commit:
git commit -m "commit message"

send out commit:
git push

send out commit from current branch to <branchname> (for new branches ):
git push origin <branchname>

pull in <branchname> into current branch:
git pull origin <branchname>

reset everything (only tracked files):
git reset --hard HEAD

reset everything:
git reset --hard origin/master

delete remote branch (use with care.. preferably not use):
git push origin --delete <branchName>

delete local branch:delete local branch:
git branch -D <branchname>