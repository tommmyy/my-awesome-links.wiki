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

```
git commit -m "Desciption"
```

## Push

```
git push origin <branch_name>
```
## Push New Branch

```
git push -u origin <branch>
```

## Switch to branch
Creates branch and switch it.

```
git fetch && git checkout -b <branch_name>
```

## Merge to master

```
git checkout master
git merge <branch_name>
```

## Example: create repo in existing project

```
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/user/repo.git
git push -u origin master
```

## Example: tag

```
git tag <version>
git push --tags

