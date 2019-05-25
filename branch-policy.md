# Branches

## Standard Branches

Master (version where the development is done with; eg during beamtime)

Stable (stable version, eg. end of some beamtime)


**Master is the default branch **- this makes pulling code during beamtime for all - especially unexperienced git users - easier.

## Further Branches

Topic depended. You may open a new brand when you have to do significant changes eg. on dependencies like the python module.

### How to add a new branch

First you do it locally in your working copy. Therefore you checkout the branch you want to create the new one from. Then you do:
```
git checkout -b [new branch name]
```
To make the branch available to everyone from the project (this is not necessary for all cases!!! you can decide whether you want to do it or not)
```
git push origin [new branch name]
```
There are even options to have locally a different name from what is on the gitlab (remote) repo. Therefore checkout the git documentation on branches.

### How to check what branches are available

see locally available
```
git branch
```

see all including those avaiable at remote / origin
```
git branch -a
```

### How to merge two branches in a nice way

Merge `branch_A_dev` into `branch_B_master`

```
git checkout branch_A_dev
git merge branch_B_master
(resolve any merge conflicts if there are any)
git checkout branch_B_master
git merge branch_A_dev (there won't be any conflicts now)
```
`branch_A_dev` could be deleted now or used for further work on its topic

### How to delete a topic branch (that is also at gitlab) after merging

first delete the remote branch (the branch on gitlab, then delete it locally

```
git push <remote_name> --delete <branch_name>
git branch -d <branch_name>
```

typically `<remote_name>` is `origin`

## How to merge from master to stable

```
(on branch development)$ git merge stable
(resolve any merge conflicts if there are any)
git checkout stable
git merge master (there won't be any conflicts now)
```

ref: https://stackoverflow.com/questions/14168677/merge-development-branch-with-master

> I generally like to merge master into the development first so that if there are any conflicts, I can resolve in the development branch itself and my master remains clean.
> 
...
> 
> There isn't much of a difference in the two approaches, but I have noticed sometimes that I don't want to merge the branch into master yet, after merging them, or that there is still more work to be done before these can be merged, so I tend to leave master untouched until final stuff.
> 
> EDIT: From comments
> 
> If you want to keep track of who did the merge and when, you can use --no-ff flag while merging to do so. This is generally useful only when merging development into the master (last step), because you might need to merge master into development (first step) multiple times in your workflow, and creating a commit node for these might not be very useful.
> ```
> git merge --no-ff development
> ```