# My Git, useful git commands
| Git command | Description | Sample
| ---- | ---- | ----- |
| git add (dir) | Add files into staging/cache space | git add . --all
| git reset | Undo git add command | 
| git status | Current status of local repository |
| git commit -m "text" | Commits changes in cache/staging area 
| git push | Pushes commit data into remote repository
|  git log origin/main..HEAD | All not pushed local commits
|  git reset --hard origin/main | Reset local repo
| git reset | Reset local changes
| git config --list |

# Stash
| Git command | Description | Sample
| ---- | ---- | ----- |
| git stash |
| git stash show
| git stash pop

# Branches 
| Git command | Description | Sample
| ---- | ---- | ----- |
| git branch | Current branch |
| git branch -a | All branches |
| git checkout /branch/ | Switch to another branch | git checkout 299
| git branch -D /branch name/ | Delete local branch

# Overwrite local changes
> git checkout HEAD^ file/to/overwrite