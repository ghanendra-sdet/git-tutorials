---
title: "Git Cheatsheet"
description: "A flat, one-page Git command reference — for when you already know the command and just blanked on the flag."
---

<div align="center" markdown="1">

# 📖 Git Cheatsheet — One-Page Reference

### Not for learning. For the moment you already know the command but blanked on the flag.

</div>

---

> [!TIP]
> Trying to actually **memorize** these instead of just looking them up? Use the
> [Command Recall Drill](./command-recall-drill.md) instead — this page is deliberately just a
> flat reference, no quizzing.

## Setup

```bash
git init                                   # start tracking a folder
git config --global user.name "Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list --show-origin            # every setting, and the file it comes from
git config --global alias.st status        # shortcut: git st = git status
git config --global pull.rebase true       # make every git pull rebase instead of merge
git config --global push.autoSetupRemote true  # first push of a new branch needs no -u
git clone <url>                            # copy a remote repo locally
```

## Daily Loop

```bash
git status                                 # what's going on right now
git diff                                   # unstaged changes, line by line
git diff --staged                          # what the next commit will contain
git add <file>                             # stage a specific file
git add .                                  # stage everything (check status first!)
git add -p                                 # stage interactively, chunk by chunk
git commit -m "message"                    # save a snapshot
git commit --amend --no-edit               # add a forgotten file to the last commit
git log --oneline                          # condensed history
git log --graph --oneline --all            # visual branch history
git log --author="Name"                    # only commits by one person
git log --since="2 weeks ago"              # only recent commits
git log -S "text"                          # commits that added or removed this text
git show <hash>                            # one commit: message + full diff
git log -p <file>                          # every change ever made to one file
```

## Branching & Merging

```bash
git branch                                 # list branches
git branch -a                              # include remote branches too
git checkout -b feature/name               # create + switch, one command
git switch feature/name                    # switch (modern alternative to checkout)
git switch -c feature/name                 # create + switch (modern form of checkout -b)
git switch -                               # jump back to the previous branch
git branch -m new-name                     # rename the current branch
git merge feature/name                     # merge into current branch
git branch -d feature/name                 # delete (safe, refuses if unmerged)
git branch -D feature/name                 # force delete
```

## Remote / GitHub

```bash
git remote add origin <url>
git remote -v                              # list remotes
git remote set-url origin <new-url>        # point origin elsewhere (e.g. HTTPS to SSH)
git branch -vv                             # each branch's upstream, and how far ahead/behind
git push -u origin main                    # first push, sets upstream
git push                                   # every push after that
git fetch origin                           # check for updates, don't merge
git fetch --prune                          # fetch, and forget branches deleted on GitHub
git log origin/main..HEAD                  # your commits not pushed yet
git remote show origin                     # remote details: URL, branches, what tracks what
git pull origin main                       # fetch + merge in one step
git pull --rebase                          # fetch + replay your commits on top, no merge commit
git push origin --delete feature/name      # delete a branch on GitHub
git push --force-with-lease                # safer forced push
```

## Stash

```bash
git stash                                  # shelve current changes
git stash pop                              # bring back + remove from stash
git stash list                             # see what's shelved
git stash push -m "note"                   # stash with a label
git stash -u                               # also shelve new, untracked files
git stash apply stash@{1}                  # bring back an older stash, keep it in the list
git stash drop stash@{0}                   # delete one stash
```

## Undo & Recovery

```bash
git restore <file>                         # discard unstaged edits to a file (cannot be undone)
git restore --staged <file>                # unstage, keep the edits
git restore --source=<hash> <file>         # bring back a file as it was in an older commit
git commit --amend -m "new message"        # reword the last commit (only if not pushed)
git revert <hash>                          # undo via a new commit — safe on shared branches
git reset --soft HEAD~1                    # undo commit, keep staged
git reset --mixed HEAD~1                   # undo commit, keep unstaged
git reset --hard HEAD~1                    # undo commit, discard changes (dangerous)
git reset --hard origin/main               # make local main match GitHub, drop local work
git clean -nd                              # preview exactly what clean -fd would delete
git clean -fd                              # delete untracked files and folders (cannot be undone)
git reflog                                 # find "lost" commits — the real safety net
git branch recovery HEAD@{1}               # recover a lost commit safely
git cherry-pick <hash>                     # apply one specific commit here
```

## Tags

```bash
git tag -a v1.0.0 -m "message"             # annotated tag (use this one)
git push origin v1.0.0                     # tags don't push automatically
git push origin --tags                     # push all tags
git tag                                    # list tags
git tag -d v1.0.0                          # delete a tag locally
git push origin --delete v1.0.0            # delete it on the remote too
```

## Fork Workflow

```bash
git remote add upstream <original-repo-url>
git fetch upstream
git merge upstream/main                    # sync your fork with the original
git push origin main                       # update your fork on GitHub as well
```

## Advanced

```bash
git rm --cached <file>                     # stop tracking, keep the file locally
git check-ignore -v <file>                 # which .gitignore rule is ignoring this file
git ls-files                               # every file git is tracking
git shortlog -sn                           # commit count per author
git rebase main                            # replay commits on a new base — own branch only
git merge --abort                          # bail out of a conflicted merge
git rebase --continue                      # after fixing a conflict and staging it
git rebase --abort                         # bail out of a rebase, back to where you started
git blame <file>                           # who last changed each line, and in which commit
git bisect start                           # hunt for the commit that broke something
git bisect bad                             # mark the current commit as broken
git bisect good <hash>                     # mark a known-good older commit; git checks out the middle
git bisect reset                           # finish and return to where you started
git remote prune origin                    # clean up stale remote-tracking branches
git format-patch -1 HEAD                   # export last commit as a patch file
git commit -S -m "message"                 # signed commit
git worktree add -b hotfix ../hotfix       # new branch in its own folder, current work untouched
git worktree list                          # every folder attached to this repo
git worktree remove ../hotfix              # delete that folder, keep the branch
```

---

<div align="center" markdown="1">

**[🏠 Main README](../README.md)** | **[🧠 Command Recall Drill (memorize these) →](./command-recall-drill.md)**

</div>
