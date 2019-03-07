# Lerna

https://www.npmjs.com/package/@lerna/publish#--npm-tag-dist-tag

# NPM

## URL Alias
```
https://www.npm.im/<package>
```

refers to 
```
https://www.npmjs.com/package/<package>
```

## Publish and Info

```
npm publish
npm info <name_of_your_package>
```

# GIT
## Staging

```
git add .
```

## Commit

```sh
git commit -m "Desciption"
```

## Push

```sh
git push origin <branch_name>
```
## Push New Branch

```sh
git push -u origin <branch>
```

## Switch to branch
Creates branch and switch it.

```sh
git fetch && git checkout -b <branch_name>
```

## Merge to master

```sh
git checkout master
git merge <branch_name>
```

## Remove branch

To delete a local branch

```sh
git branch -d the_local_branch
```

To remove a remote branch (if you know what you are doing!)

```sh
git push origin :the_remote_branch
```

## Changing remote origin 
```sh
git remote set-url origin git://new.url.here
```

## Example: create repo in existing project

```sh
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/user/repo.git
git push -u origin master
```

## Example: tag

```sh
git tag <version>
git push --tags
```

## Example: Blame for the line 100 in the file

```sh
git blame -L 100 -- some_file_path
```

## Example: Show log for the line 100 in the file

```sh
git log -L 100,100:some_file_path
```

## Sync masters between fork and original repo
1. https://help.github.com/articles/configuring-a-remote-for-a-fork/
2. https://help.github.com/articles/syncing-a-fork/

## Apply stash to different repo

https://gist.github.com/alexeds/3641372
https://stackoverflow.com/questions/3973034/export-a-stash-to-another-computer

## Rebase all to initial commit

```sh
git rebase -i --root
git push --force
```

## Ignoring files in local clone

```sh
echo tags >> .git/info/exclude
```

add folder `tags` into exclude

## Renaming a branch

If you want to rename a branch while pointed to any branch, do:
```sh
git branch -m <oldname> <newname>
```

If you want to rename the current branch, you can do:

```sh
git branch -m <newname>
```

## Submodules
https://gist.github.com/gitaarik/8735255
