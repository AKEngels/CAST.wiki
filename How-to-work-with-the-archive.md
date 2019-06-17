# How to work with the archive

## Motivation
At some point, it became evident that we have too many branches that are not actively developed anymore but also have not been merged into devel cluttering up our repository. Since we do not want to permanently delete them, we decided to move them into an archive which can be found at https://github.com/AKEngels/CAST-archive.

## Adding a remote to your local repository
A remote pointing to the archive makes it convenient to push to and pull from it. It can be added with:
```
git remote add archive https://github.com/AKEngels/CAST-archive.git
```

## Checking out a branch from the archive
If you, for some reason, need to checkout an archived branch, you can do so with:
```
git fetch archive # Assuming that your remote is named "archive", as suggested above
git checkout --track archive/<desired_branch>
```

## Moving a branch to the archive
First, check out the branch you want to move. Then, push it to the archive, setting its tracking information:
```
git push --set-upstream archive <branch_to_be_archived>
```
You can check whether this worked using `git branch -vv` which should show something like:
```
* dftbabyQMMM               f8aef674 [archive/dftbabyQMMM] ignore premake5.exe
```
Notice that this branch is set to track the remote branch from the archive, not origin. Next, it can be deleted from the main repository with:
```
git push -d origin <branch_to_be_archived>
```
If you want to delete the archived branch from your local repository as well, you can do so by checking out a different branch (e. g. devel) and then executing:
```
git branch -d dftbabyQMMM
```
