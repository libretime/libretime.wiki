## Force Push Flow

Here is the git workflow I mostly use when you see me (@hairmare) force pushing. 

Buyers beware, if something goes wrong I'm ready to `git reflog` my way out of issues.

```bash
cd libretime-working-copy

# get master up to date before I start features
git checkout master
git pull origin master

# if the pull fails and my master is dirty due to local edits I usually use stash
# 1. stash local changes
git stash
# 2. rerun pull
git pull origin master
# 3. apply (pop) stash onto updated working copy
git stash pop stash@{0}

# once my master is up to date i start a feature branch for everything I work on
git checkout -b <branchname>
# I usually use a folder structure like branch naming convention

# Once I'm on a branch I hack away and commit my results
# The `-p` flag makes it easy to only stash the changes I actually want to commit
git add -p
# When I commit I mostly use commitizen
git cz
# Sometime I also directly use commit
git commit

# After having committed and tested something it's time for a push
git push <forkname>

# Now I wait for travis and maybe do more local testing
# If something is still wrong with the code I often amend/force-push

# 1. I fix the code and then stage the fix
git add -p
# 2. I add the fix to the previous commit by rewriting the commit
git commit --amend
# 3. I force push to the fork
git push <forkame> --force-with-lease

# I repeat this until I am ready to open a PR. I try to keep force-pushing on open
# PRs at a minimum.

# If a PR is open and needs rebasing I do the following steps.
# 1. temporarily switch to master
git checkout master
# 2. update master
git pull origin master
# 3. switch back to branch
git checkout <branchname>
# 4. rebase branch onto master
git rebase master
# 5. if all went well, force push back up
git push <forkame> --force-with-lease

# All of this only works when I'm the only one commiting on a branch, if the branch
# has commits by others I use the traditional merge model

# one last thing, if anything goes wrong and you realize you're last rebase made
# thing worse and you'd like the old one back... first of all learn to reflog, that
# gets you out of practically every situation
git reflog --help
# or if you still know the sha sum of the old branch (ie. from github in an open PR)
# (on a clean working copy)
git reset --hard <shasum>
git checkout -b <newbranch>
```