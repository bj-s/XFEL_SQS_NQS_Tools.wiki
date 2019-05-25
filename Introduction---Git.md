# getting started with git

## Initial Setup 
see [Initial Setup (user)](initial-setup-(user))

Turn on saving of credentials indefinitely from next login on

```
git config credential.helper store
```

## How to operate git  - basics

To get the most recent version (eg after somebody updated the code (see below)) execute from the directory of the git:
```
git pull
```

After you worked on the files and may implemented a new feature you can stage files for a commit by:
```
git add <filename>
```

You can do this for multiple files. After you added all files relating to this new feature you may make a commit
```
git commit -a -m "Implemented <you new feature here>"
```

You can then push the commit into the Experiment repository so that everybody can profit from your new feature
```
git push
```
To see what files have changed and what files are staged for commit you can use the command
```
git status
```

# Notes BjoernS
`git clone [URL]` clones repository, but not all branches

see all available branches with  `git branch -a`

setup another (already existing) than default branch eg.: `git checkout python_module` (when git branch -a lists eg `remotes/origin/python_module`)

