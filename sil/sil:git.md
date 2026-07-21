

[TOC]

---



### origin

git was a tool developed by linus torvad. it is a tool used for version control. comprised of commits, which is just a series of changes tied to an author w/ a time stamp. you can branch from commits, revert commits, and even squash several commits into one.

### porcelain and plumbing

title is an analogy for how we interact with git, when you take a shit you sit on the porcelain and use the handle to flush it down, all of the plumbing is hidden from you. 

*porcelain*

- git status
- git add 
- git commit 
- git push
- git pull 
- git log

*plumbing *

- git apply
- git commit-tree
- git hash-object

## setup

### git user config

how do you identify yourself? by setting add a user.name and user.email to the git config. which is either a global that lives in you root directory or it lives in a projects .git directory.

```javascript
git config --add --global user.name "username"
git config --add --global user.email "username@email.com"

cat ~/.gitconfig
```

theres also local configs which exist in each repository you can any key value pair you may want to add but git will ignore most, so they are just there to help you.

```javascript
❯ git config --add --local test.ceo thedwncmpy
───────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
       │ File: config
───────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   1   │ [core]
   2   │     repositoryformatversion = 0
   3   │     filemode = true
   4   │     bare = false
   5   │     logallrefupdates = true
   6   │     ignorecase = true
   7   │     precomposeunicode = true
   8   │ [remote "origin"]
   9   │     url = git@github.com:edolivar/personal-site-simple.git
  10   │     fetch = +refs/heads/*:refs/remotes/origin/*
  11   │ [branch "main"]
  12   │     remote = origin
  13   │     merge = refs/heads/main
  14   │ [test] <-- this is a section
  15   │     ceo = thedwncmpy
───────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

❯ git config --get test.ceo
thedwncmpy

```

### git branch config

when initializing git in a project you can set what the default branch is called, up until recently its default was ‘master’ but nowadays it’s ‘main’,

```javascript
git config --add --global init.defaultBranch master
cat ~/.gitconfig

#extra config
git config --add --local pull.rebase false // git will merge on a pull
```

## commands

### initializing a repo

a good way to think about a repo is you for each project you will typically setup one github repo. when you init a repo you also create a hidden .git directory that store all the information git needs for internal tracking and versioning.

```javascript
git init //initialize a git
```

### status

after creating a git repo, we have starting tracking. this mean that files can be in either of the following categories: (1) *untracked*: hasn’t been seen by git, (2) *staged*: to be included in next commit, (3) *committed*: saved in repo’s history.

```javascript
git status //shows current state of the repo
```

### add

if you have created a file(s) you may not want to track everything you added or you may want to break it up into several commits for clarity sake.

```javascript
git add <file name | pattern > //adds file(s) to staging area so they may be commited
```

### commit

after you have staged files with add you are now able to create a snapshot of the repository at that point in time. you can also give you commit a message to describe what was accomplished by the commit.

ps. git is not just storing the diffs its storing the entire history per commit.

```javascript
git commit -m "message"
git commit --amed//change git message (changes SHA)
```

### log

if you want to take a look at the history of commits like looking at you google chrome history, this is the command for you. the main components (1) who made the commit, (2) when the commit was made, and (3) what was the change. each commit has a unique identifier called a ‘hash’.

**how is a hash generated?**

- commit message 
- author 
- time and date
- parent commit

```javascript
git log //simple 
git --no-pager log -n 10 --oneline --parents //complex with tons of flags
```

> [!NOTE] terminal tool “find” helps us find directories or files in a file tree

.git/objects

commits are objects that are stored in the .git/objects directory. the naming convention is very similar to cdn to prevent the directory from getting to large which can lead to issues (inode). 

### looking at a commit

when you go to look at a commit and you cat it out you won’t get anything because it has been compressed to raw bytes. 

> [!NOTE] terminal tool “xxd” prints out raw binary in hex

  ‘git cat-file -p *commit hash* prints content of a given commit
this is more of a plumbing command where vs git log porcelain command

```javascript
❯ git cat-file -p 4860b5d
tree d62c6d6c33ffa912ce809ab86040c2f578932066 
parent 2cc75a5caeeb9b8190013cf69dd72fc7db0d0e30
author thedwncmpy <thedwncmpy@thedwncmpys-MacBook-Pro.local> 1774890698 -0400
committer thedwncmpy <thedwncmpy@thedwncmpys-MacBook-Pro.local> 1774890888 -0400

//git cat file the tree
❯ git cat-file -p d62c6
100644 blob 5ef6a520780202a1d6addd833d800ccb1ecac0bb    .gitignore
100644 blob f3f6ef32d5c204c4981c9b7bbfbf850474967440    GEMINI.md
100644 blob e215bc4ccf138bbc38ad58ad57e92135484b3c0f    README.md
100644 blob c85fb67c463f20d1ee449b0ffee725a61dfb9259    eslint.config.mjs
100644 blob e9ffa3083ad279ecf95fd8eae59cb253e9a539c4    next.config.ts
100644 blob a43902c3999953fc3a51fad5faf87f483c80d8cb    package-lock.json
100644 blob 616204b3750f476f3f419f248fc9a970ff185159    package.json
100644 blob 1740ada9d138345f1dc4c5be8a40365fecd73de6    pnpm-lock.yaml
100644 blob c7bcb4b1ee14cd5e25078c2c934529afdd2a7df9    postcss.config.mjs
040000 tree eb6dcf06a53a596df3e800b22b9592e8025eb219    public
040000 tree 401db100a9ec6c70a87c36b9b9fc46dab682570b    src
100644 blob c1334095f876a408c10f2357faaced969ec090ab    tsconfig.json

//git cat file a file will give you the whole file not just the differences.
```

**tree **- gits way of storing a directory** **

**blob **- gits way of strong a file 

**how git stores all files**

most people including myself previously believed that git stores deltas of the files that change … that’s incorrect. each commit tree (unique tree hash) stores all of the references to the files in the directory if they haven’t changed it will just point to the same hash. 

### branch

lets say you want to add a toggle for light and dark mode instead of working directly on the main branch we can branch off a commit (MCA) and work. people can continue to push to main no problem.


**branch commands**

```javascript
git branch // what branch am i on ?
git branch -m oldname newname // rename branch
git checkout -b | git switch -c // create a new branch
git checkout | git switch // swithc branch
git branch -d //delete a branch, can use capital d to force
```

important to know that when you create a new branch it will be setup from you current head location. 

### merging

when you branch off of lets say main, we have two sets of history and we want to be able to merge it all back into one continuous history.

how can we achieve this? *merge commit*

**what is a merge commit?**

we take the MCA (most common ancestor), merge all of the commits from that commit to form a ‘super’ commit that has two parents. in the log for a merge commit you will see it has three hashes: (1) its own, (2) parent 1, (3) parent 2.

**what is a fast forward merge?**

lets say we branch from main and we add some commits to the new branch, we are able to fast forward merge in the case where the MCA doesn’t have any commits added to it. in broader terms the branch the tip of the branch we are merging into is also the MCA.

```javascript
git merge 'target branch name' //you have to be in the src where you want to pull changes into
```

### rebase

lets say you have a main branch and you create a feature branch. lets say main gets a few more commits. if you want to avoid a merge commit and just want a clean linear history you can rebase. which will essentially move you branching point to the tip of main and replay the commits. if you have conflicts you would have have conflicts when merging (so rebase isn’t the problem).

good advice: don’t rebase main or a public branch, always try to rebase you private branches to keep commits linear. you may want to squash you commits before adding them to main.

### reset

command used to undo the last commits or changes in index (staged but not committed. 

```javascript
git reset --soft COMMITHASH
```

*—soft *- will allow you to keep all of you changes, committed changed will become uncommitted, while uncommitted changes will remain staged or unstaged.

```javascript
git reset --hard COMMITHASH
```

*—hard *— this will undo changes from the last commit and clear out you index(stage) and working tree (this doesn’t affect untracked files). 

### remote

an external repo with mostly the same git history as our local repo.

```javascript
git remote add <name> <uri> //can be another local repository
git merge <name>/main
```

if you git fetch it will download all of the contents of .git/objects. but the history isn’t setup yet. just as you can merge branches within a single local repo, you can do the same thing between local and remote repos branches.

## git ≠ github

git is an open source version manager while github is just a place to host a remote (which is just a repo). you use one of these version managers so (usually members of a team) have a centralized place to push code to.

```javascript
git remote add origin <github uri> //origin is the name of the remote
git ls-remote //check what remote repose you are tracking
```

### git push

this command pushes local committed changes to any remote repository.

```javascript
 
git push origin <localbranch>:<remotebranch> // local branch to a specified remote branch
git push origin :<remotebranch> // delet a remote branch by pushing an empty branch

#you can add the --force flace the make a remote branch match a local branch
```

### git pull

we mentioned fetch but that only serves to retrieve local data from another git repository. when we want to pull changes down from a remote repo (usually hosted on github) we want to use git pull.

```javascript
git pull [<remote>/<branch>]
```

### git pr

a way to propose some changes. allow others to see changes before they are merged into a codebase. this functionality is exclusive to github.

### git ignore

if there are files that you don’t want to track. for those files and folders we add them into the .gitignore file. you can also nest .gitignore in subdirectories for more precision.

```javascript
#.gitignore
node_modules // ths will ignore every directory that his this in its file path or it matches the filename
```

### .git/info/exclude

similar to .gitignore, it excludes files that may be relevant to how you develop without having to expose or update the .gitignore. you can think about a .gitignore being shared where exclude will only apply to you.

### fork

a fork is you own copy of a repo. this allows you to freely experiment with changes without affecting the original project.

workflow:

(1) fork

(2) clone personal fork

  (2a) add youself as a contributor to the repo, a directory called .git/contributors. add you username and github

(3) makes changes on local repo

(4) add those changes to the copied fork

(5) pr from copied fork to OG

### head

refers the to current branch you are on. you can look it you .git directory and you will find that is is the path to the branch or tag you are at.

### reflog

like git log but instead logs the changes to a specific reference (tips of branches or other references) that has happened overtime. the default behavior tells us about the ***head***.

this is extremely useful if you delete a commit that you meant to merge over but forget to. you can copy the contents of each individual file in the commit or just merge the commit.

> [!NOTE] you can merge with a tag branch or commit this is know as a ‘commitish’ something that can be resolved to a commit

### conflicts

working within commit is great when no ones is messing with the same file, but there are instances where changes are done to the same line in the same file.

in a merge conflict when decide what changes to keep the top represent your current branch, and the bottom represent the target branch. you can decide which to keep or both in some cases.

***ours ***- the branch you are on

***theirs ***- the branch being merged

```javascript
git checkout --ours <file path>
git checkout --theirs
```

### git rerere

reuse recorded resolution, git will remembered how you resolved a particular chunk so the next time it sees that conflict git can automatically resolve it.


### git squash

allows you to take a series of commits and squash them into a single commit.

```javascript
git rebase -i HEAD~n //start a rebase in interactive mode change 
										 //all but first commit to s or squash  
										 //HEAD~n is how we reference the last n commits
```

### git stash

records the current state of you working directory and staging area. think of it as you computers copy and paste clipboard.

```javascript
git stash | --message "..." //stash current working directory 

git stash list -p
git stash pop | stash@{} //apply and remove
git stash apply | stash@{} //apply without remove
git stash drop | stash@{}//remove without apply
```

### git revert

in the event when you want to undo a commit but you want to keep the history so that you can see that you made a mistake. similar to reset but you get a commit. 

### git diff

allows youo to see the difference between different (commits, working tree, etc). 

```javascript
git diff //diff between working tree and last commit
git diff HEAD~` // differences between the previous commit and current state
git diff <commithash1> <commithash2> //diff between two commits
```

### git cherrypick

allows you to take a single commit from a branch, without having to merge or rebase all of the commits associated with that branch.

```javascript
git cherry-pick <commit-hash>
```

### git bisect

find a commit using binary search (usually for a bug). you can use a script to determine good or bad based on script return value0

```javascript
git bisect start
git bisect bad <commit> #no commit uses current
git bisect good <commit> #no commit uses current
#repeat either of the following
git bisect good | bad
#once done
git bisect reset
```

### git worktree

a directory in you file system where code you are tracking exist. it includes tracked files, untracked files and modified files. its like having an extra repository that can look at its own branch and it has its own space in the file system. it appears as a branch prefixed with a ‘+’.

```javascript
git worktree list
git worktree add <path> [<branch>] x
git worktree remove worktree_name
git worktree prune // you have to manually delete the directory first
```

### git tags

immutable pointer to a commit.

```javascript
git tag // list out tags
git tag -a "tag name" -m "tag message"
git push --tags 
```
