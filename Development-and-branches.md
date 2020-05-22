(taken from here: https://github.com/Beep6581/RawTherapee/issues/3660)

Q: When I clone the RawTherapee repo, which branch will I find myself in?A: `dev`.


Q: I make development builds, which branch do I use?
A: `dev`.

Q: Why call it "dev"?
A: It's clear that it's development, and it's shorter to type. Furthermore, `AboutThisBuild.txt` for development builds will show that they come from branch `dev` - it's very clear that this is not a release.

Q: The "A successful Git branching model" link calls the branch `master`, you call it `releases`, why?
A: Two reasons. The first is that we already have a branch called `master` and I don't want to delete it yet for safety reasons, and I don't want to create a new one using the same name. The second reason is that when a user runs a release, they will see a branch name in `AboutThisBuild.txt`. It would be appropriate for this branch name to be `releases`.

Q: Are branches `releases` and `release-5.1` the same thing?
A: No, they are two different branches. `release-5.1` is temporary and gets merged into `releases` and tagged, then `release-5.1` gets deleted. Branch `releases` must never be deleted.

Q: Why delete release-* branches?
A: There is no need for them once they get merged into `releases`. Commits made directly into them should get cherry-picked into `dev` if necessary.

Q: Why do I still see `master` and `gtk3` when I do `git branch -a`?
A: Because I could not "rename" them, I had to create new branches based off of them. These `master` and `gtk3` branches will get deleted in the future, once we're sure that everyone is using the new system. Do not commit anything to the `master` or `gtk3` branches - they are dead.

Q: Will there be merge conflicts using this scheme?
A: Yes. Merging `releases` back into `dev` may produce conflicts. Nothing unusual.

Q: Do I need to do anything?
A: Get all updates using `git fetch --all`. If you are working on any feature branches, do one final merge:
`git checkout master && git pull && git checkout yourfeaturebranch && git merge master`
Or if your feature branch uses GTK3 then
`git checkout gtk3 && git pull && git checkout yourfeaturebranch && git merge gtk3`
You may also want to delete the local copy of `master` and `gtk3` from your system so that they don't tempt you, `git branch -d master` and `git branch -d gtk3`.