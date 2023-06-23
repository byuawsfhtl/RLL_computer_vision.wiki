# Introduction to Using GitHub
This page will (hopefully) introduce you to the basics of the practical uses of Git and GitHub. It is strongly recommended that you use Git for version control and that you collaborate on your projects using GitHub. This will make turn-over transitions easier and streamline your work in a very powerful way. As you leverage GitHub's power, you will find yourself to be so much more productive.


Still not convinced? Think about your own time starting in the Lab. Were you able to easily find the code you needed and were you able to immediately understand what the code was doing, who did what, and what you need to finish? No? That's the power of GitHub, baby. 

# Git

# Why use Git

We use git for version control. This gives us several advantages.
1. This lets us work on code while it's running elsewhere
2. If we make a mistake we can revert to a previous working version
3. This allows for multiple people to work on the project simultaneously from different computers.

# General Git workflow

In git we have 2 main versions of our code. Main and Dev. Main is where our current running process is. Dev has updates that we're testing. If it passes the tests, we merge dev into main so main has all the new code.

the Structure looks like this.
- Master/Main <— Dev <— Task Branches

You'll notice that dev has task branches coming off of it. That's where we do all of our coding. the branch will be a copy of dev that we work on. Then when its done we'll merge the branch into Dev to be tested.

## Key points:

- Main holds our "production" code and should always be working.
- Dev should also be in a “working state” meaning the code compiles and runs.
- Once tested Dev gets merged to main.
- We work on branches off of Dev and merge to Dev when we're done.
- Nobody ever makes changes directly to main or dev. always done through branches off dev.




# Cloning (downloading) a git repository onto your computer

*Note: all of these steps are done on a Unix based command line. if you're on a mac you don't need to do anything different. if you're on windows you can download a Unix based command line program. for example Git Bash.

### 1. Download Git
https://git-scm.com/downloads

### 2. Navigate to wherever you want the code on your computer

Use cd (change directory) command to navigate through the folders (directories) on your computer

```bash
cd path/where/you/want/your/code
```

### 3. Clone the repository
Go to the github repository you want to clone. there is a green button that says code towards the top. Click it and it will give you a https link to use in the next step.

use the "git clone" command to clone the repository

```bash
git clone https://github.com/fake_github_repo.git
```

*Note: git, github and git bash are 3 distinct things.
git: a version control software. manages branches, conflicts ect..
github: online code backup, storage, and sharing service powered by git
git bash: a local Unix based command line program. made by the makers of git*




# Making new branches

### 1. Check branches
now that the repository is on your computer use the "git branch" command to see the available branches

```bash
# Shows branches on your machine
git branch
```

You should see main, dev, and maybe some other ones that people are working on. There's probably a star on main. meaning that's the branch you're currently on

### 2. Switch to dev branch
use "git checkout" to switch to the dev branch. when you do this a bunch of the files might change on your computer. Its an entirely different version of the code! then do git pull to make sure dev is synced online.

```bash
# swiches to dev branch then pulls the lastest version from github
git checkout dev
git pull 
```

### 3. Create a new branch
use "git checkout -b" to create and switch to your new branch.

```bash
# Creates and switches to new branch
git checkout -b nameOfNewBranch
```

Since you had dev checked out before, your new branch has a copy of the dev code that you can change. you branched off of dev.




# How to use your branch (add, commit, push)

### 1. add or change some files
add a new file to your branch. use the nano command to make and edit a text file

```bash
# use nano editor to create and edit new file
nano example.txt
```

once you're done writing something ctrl o saves and ctrl x exits.

### 2. push your changes to Github.

You need 3 commands to push your changes to Github.
"git add ." this adds all your file to the git stage. only staged files will saved locally or online by git.
"git commit" this commits the change to your branch along with a message. now it's an official local version. you can revert to previous commits or make more.
"git push" This sends your commits to Github and saves everything online.

*Note "git add ." will only track added and updated files where "git add -A" will also track files you deleted. or in other words use -A if you want to delete files from previous commits and the online backup*

```bash
# save code and upload to github
git add .
git commit -m "added example.txt"
git push
```

*Note: your first time pushing to github it might come up with an error. it will say something about having an unset upstream. use the command it suggests to set the upstream path. This tells git where to send your code when you push online*


### 3. See your changes on Github

Navigate to the repository on github.com and look for your branch. then look for the file you added. your new file should be saved online!




# Merge changes into dev

Now that you have a branch with committed changes, let's put your changes onto the dev branch so they can be tested.

### 1. Make sure you have dev's latest changes
Before you put your changes onto dev, you want to make sure you have the latest version of dev. For example somebody else may have merged changes into dev now it's incompatible with the version you originally branched off of.

```bash
# updates your brach with dev's changes then uploads to github
git pull origin dev
git push
```

This will update your branch, but all of your changes will still be there. 

*IMPORTANT: run this command frequently so you always have the most updated version of the project. You should run this daily*

### 2. Create a pull request

Now to merge your code into dev we need to create a pull request. You do this on github.com. it requests pulling your code into dev.
to do this you'll need to:

- go to the github repository online
- navigate to the pull request tab
- start a new request. Dev pulls your branch. dev <--- newBranch
- add your team lead as a reviewer

*IMPORTANT: By default the pull request will try to pull into main. make sure you're pulling into dev and not main*

Now your team lead will review all your code. If it looks good they will merge it into dev.



# Delete your branch

now that your task branch is complete you can delete it. you can't delete a branch that you have checked out. You'll have to switch to dev first.

```bash
# Switch to dev branch then delete old task branch
git checkout dev
git branch -d branchName
```

This will delete the branch off of your computer. The online backup on github might still exist though. Normally the team lead will delete the online backup when they finish the pull request, but if they didn't you can run this command.

```bash
# Deletes online backup of branch from Github
git push origin -d branchName
```

Remember all your code is merged into dev now, so there's no reason to keep the old task branch or it's backup.




# Done!

now you've completed a normal workflow! you will repeat the process of creating a branch and merging it to dev for every task you complete.




# Trouble shooting

### git wont let you switch branches because of "untracked files"

this means you have edits or new files that you want on a specific branch, but git wont let you switch. For example let's say you accidentally make some edits on main or dev that should be on your branch. To solve this you can stash the changes and move them to another branch

```bash
git add . # stage the chages to track them
git stash  # stash all the changes
git checkout branchName  # Switch branches
git stash pop  # get you changes out of the stash
```


### git requires my username and pass for every push/pull

you can save your credentials locally and tell git to look there instead of asking you. Don't store your github password this way. use github's access tokens instead.

```bash
cd ~
git config --global credential.helper store
echo "https://${username}:${access_token}@github.com" > ~/.git-credentials
```


### How to undo a commit

let's say you committed something that you didn't want to. for example a large image directory that is too big for github to back up.

```bash
# undoes most recent commit
git reset HEAD^
```

all your changes from the latest commit are still there, but you can edit/remove what you want then commit again.

## Video Tutorials 
These videos will help get to know conceptually the fundamentals of Git, including the idea of branches, merging, and where GitHub fits in the whole picture. 

- [Introduction to Git- Core Concepts](https://youtu.be/uR6G2v_WsRA)
- [Git Branch Merging](https://youtu.be/FyAAIHHClqI)
- [Using Git in VS Code](https://youtu.be/F2DBSH2VoHQ)

## Basic Theory and Vocabulary
Git always works on a branch. The main branch has the very original name of "main" and is the base/default branch. You shouldn't work directly in main for a few reasons: 
- if you mess up your code it is very difficult to return to a working version of the code
- you have much less freedom to experiment. If the main is public (in the case of software development) you can't really change/fix the code without messing up the code for everyone who uses it. 

You and your collaborators should always work in different branches and merge the branch to main often (some unit of work-time or progress; it is completely up to you).


## install
To use Git (and eventually GitHub) you will need to have Git installed on your device. Use [these instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to install to your own platform. 

## Git CLI

## Git via IDE
It will likely be so much easier to use Git in your IDE than try to access version control through CLI. How to do this will depend on your IDE. We will discuss how to do this in the two most popular IDEs in our lab: Pycharm and VS Code.

### Pycharm

Navigate to Settings>Version control. Press the plus sign. 

<img width="650" alt="Screenshot 2023-02-09 at 2 53 05 PM" src="https://user-images.githubusercontent.com/105737771/217947953-e9ac4d32-5018-4ce9-b4f2-3a7875d09c5a.png">

Note that you need to have Git pre-installed. Select your directory and select "Git" in the drop-down. 

<img width="650" alt="Screenshot 2023-02-09 at 3 01 01 PM" src="https://user-images.githubusercontent.com/105737771/217949238-54b0b1bd-2bfb-40ae-a92e-e92c9a906984.png">

Git should now be enabled.


To set up GitHub, navigate to "GitHub" under "Version Control" and press on the plus sign. 
<img width="650" alt="Screenshot 2023-02-09 at 3 04 42 PM" src="https://user-images.githubusercontent.com/105737771/217949773-1685e09a-9663-43ba-9659-68b5a4c9eb4d.png">

You can select either option, but in general, logging in with a token is much more effective and gives you consistent access for a longer period of time. 


To generate a token: 

either navigate directly to Github.com, or select "generate" which will navigate you directly to the token generation page. 


<img width="541" alt="Screenshot 2023-02-09 at 3 11 47 PM" src="https://user-images.githubusercontent.com/105737771/217950985-7de9e48c-7ee9-46a4-bab0-95ee48a84be3.png">

You will need to sign into GitHub. you should then see a page entitled "New personal access token". Name the token whatever you want, but it should be something descriptive so you know you are using this token for PyCharm. This page lists all of the permissions associated with this token. You should set the expiration to several months away at least. Otherwise, you will be constantly setting up new tokens to establish your Git remote. 

The suggested tokens have already been pre-selected. Under *admin:org* you will want to select *write:org*, the other options should be fine. 

**Note: GitHub often changes the ways public keys are handled so it is possible these options are out of date. When in doubt, just accept whatever default options Pycharm selects.**

<img width="773" alt="Screenshot 2023-02-09 at 3 38 58 PM" src="https://user-images.githubusercontent.com/105737771/217955252-017e8f83-f5ef-41dd-9909-527eec19cfb8.png">

If you navigate directly, selection settings in the menu with your GitHub handle, go to the bottom of the side menu and select "Developer settings"> "Personal Access Tokens"> Tokens. Make sure that the following options are selected: 

- repo
- workflow
- write:org
- gist

Select "Generate" and copy the generated code. Insert this code in the Token field in PyCharm and select "Add Account". 
You should be good to go after this!
### VSCode



## Making Commits

### PyCharm


# GitHub Best Practices

For RLL, GitHub is a powerful took for collaboration. 

## commits

You should commit often, but you don't need to always merge the branch into main. Commits should always have a relevant comment. Here are a few bad ones: 

<img width="1171" alt="Screenshot 2023-02-09 at 4 02 04 PM" src="https://user-images.githubusercontent.com/105737771/217958527-a85b5396-ac73-4ae2-b26d-cdb7c7830ae8.png">

Comments like "idk" and "chgs" don't say anything about what changes are actually reflected. It actually makes it much more difficult for collaborators and new RAs to understand your code. *Don't do this.*


Here are examples of good commit comments: 

<img width="845" alt="Screenshot 2023-02-09 at 4 05 46 PM" src="https://user-images.githubusercontent.com/105737771/217958960-4dd358ec-ccf8-49e1-aa3e-5a0aa0ed0e32.png">

These are brief, descriptive, and helpful for others to know your intentions. 


## ReadMe

The ReadMe is perhaps the single most important document for a new RA or collaborator to understand your code. Here, they can learn about what it is supposed to do, how to initialize it, what steps still need to be done, necessary packages, etc. Here is an example of an OK ReadMe. 

<img width="879" alt="Screenshot 2023-02-09 at 4 09 19 PM" src="https://user-images.githubusercontent.com/105737771/217959457-85168984-a23b-4116-802a-b156e0313d0a.png">

It describes the project, its goals, and where to get the data, but it is pretty limited beyond that.

For an example of an extremely helpful ReadMe: go to [this repository](https://github.com/Record-Linking-Lab/1940_census#1940_census). You can also take a look at the source code for your favorite package on GitHub and see how they write their ReadMe if you want an example of a highly technical yet extremely helpful ReadMe; we don't expect that level of precision or detail. 


industry-standard ReadMes follow this format([source](https://guides.lib.berkeley.edu/how-to-write-good-documentation)): 


![README_Sample](https://user-images.githubusercontent.com/105737771/217962590-7b38d683-7a53-4d69-9a8c-3ebd718cdfaf.png)


Understanding that the lab is at a point it may start outsourcing some processing or otherwise sell its programs and services, you are encouraged to follow this standard. 

## Documentation

Documenting your code is primordial for smooth transitions into new projects. You will make a new RA or collaborator very happy if you are able to document your code appropriately. Just think back on your time as a new RA and consider how much better off you would have been had there been some sort of documentation. 

Besides the ReadMe, documentation exists in three forms: block comments, docstrings, and variable names. 

### comments
You do not need to comment every line, but you should still comment, especially on difficult lines. Separating the code into "blocks" with good spacing and giving each block a title for what it does goes a really long way. 

Here is an example of visually helpful spacing and commenting. 

<img width="867" alt="Screenshot 2023-02-09 at 4 18 34 PM" src="https://user-images.githubusercontent.com/105737771/217960784-038f87dd-51c4-4a26-888e-722863dbef4f.png">

At the beginning of the document, you should always have some kind of statement about what the script does. 
<img width="947" alt="Screenshot 2023-02-09 at 4 20 31 PM" src="https://user-images.githubusercontent.com/105737771/217961078-4931a8e7-2149-4faa-b60b-46a07f2eb8d8.png">

Here is a generally accepted list of rules to consider when writing comments ([source](https://stackoverflow.blog/2021/12/23/best-practices-for-writing-code-comments/)): 

1. Comments should not duplicate the code.
2. Good comments do not excuse unclear code.
3. If you can’t write a clear comment, there may be a problem with the code.
4. Comments should dispel confusion, not cause it.
5. Explain unidiomatic code in comments.
6. Provide links to the original source of copied code.
7. Include links to external references where they will be most helpful.
8. Add comments when fixing bugs.
9. Use comments to mark incomplete implementations.


