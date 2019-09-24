### Git rebase  (Pull in latest changes from 'develop' to your branch)
If you have already pulled the latest 'develop' changes (into your local 'develop' that is), then you can do a simple:<br>
`git rebase develop branchXY`<br>
What this does:
 - Rolls back your branch 'branchXY' to a point in common with 'develop'
 - Pulls in the new commits from 'develop'
 - Re-applies 'branchXYs' commits on top without making a merge commit.

This will require a force push to update a remote repo like github, but as long as it is a PR, nobody should really care much about the commit log when doing a rebase anyway.<br>
In my opinion this makes keeping multiple branches in sync with a main branch so much easier.

### Git fixup  (Change a previous commit)
This lets you add changes to any previous commit, not just the last one (for that, use `git commit --amend` instead).
```
git add <your fixed files>
git commit --fixup=OLDCOMMIT
git rebase --interactive --autosquash OLDCOMMIT^
```
What this does:
 - Makes a new commit at head
 - Rolls back
 - Squashes OLDCOMMIT with the new commit
 - Rebases the rolled-back commits on top of the new fixed commit

This will require a force push to update a remote repo like github. But it is great when you are working on a PR where you want to make multiple commits for ease-of-review or to separate changes, because you just know you'll need to modify those previous commits just as soon as you have made another after it. (I recommend experimenting a little with this one before using it for real, just to get a feel for how it actually works).
