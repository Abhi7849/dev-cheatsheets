# Git Cheat Sheet

[← Back to index](README.md)

## Setup (one time)
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```

## Start a repo
```bash
git init                     # new repo in current folder
git clone <url>              # copy a repo from GitHub
git status                   # what changed?
```

## Daily workflow
```bash
git add file.py              # stage one file
git add .                    # stage everything
git commit -m "Add feature"  # save a snapshot
git log --oneline            # short history
git diff                     # unstaged changes
git diff --staged            # staged changes
```

## Branches
```bash
git branch                   # list branches
git switch -c feature-x      # create + switch
git switch main              # switch back
git merge feature-x          # merge into current branch
git branch -d feature-x      # delete merged branch
```

## Remote (GitHub)
```bash
git remote add origin <url>
git push -u origin main      # first push
git push                     # later pushes
git pull                     # get latest changes
git fetch                    # download, do not merge yet
```

## Undo mistakes
```bash
git restore file.py          # discard unstaged changes
git restore --staged file.py # unstage, keep changes
git commit --amend           # fix last commit message/files
git revert <commit>          # safe undo (new commit)
git reset --soft HEAD~1      # undo last commit, keep changes staged
# Careful: reset --hard deletes changes permanently
```

## Stash (save work temporarily)
```bash
git stash
git stash list
git stash pop
```

## Tags
```bash
git tag v1.0
git push origin v1.0
```

## Useful
```bash
git log --oneline --graph --all
git show <commit>
git blame file.py            # who changed each line
```
