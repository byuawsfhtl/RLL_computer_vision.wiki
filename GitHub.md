#Introduction Using GitHub
This page (hopefully) will introduce you to the basics of the practical uses of Git and GitHub. It is strongly recommended that you use Git for version control and that you collaborate on your projects using GitHub. This will make turn-over transitions easier and streamline your work in a very powerful way. As you leverage GitHub's power, you will find yourself to be so much more productive.


Still not convinced? Think about your own time starting in the Lab. Were you able to easily find the code you needed and were you able to immediately understand what the code was doing, who did what, and what you need to finish? No? That's the power of GitHub, baby. 

#Git

##Video Tutorials 
These videos will help get to know the fundamentals of Git theory, including the idea of branches, merging, and where GitHub fits in the whole picture. 

- [Introduction to Git- Core Concepts](https://youtu.be/uR6G2v_WsRA)
- [Git Branch Merging](https://youtu.be/FyAAIHHClqI)
- [Using Git in VS Code](https://youtu.be/F2DBSH2VoHQ)

## Basic theory and Vocabulary
Git always works on a branch. The main branch has the very original name of "main" and is the base/default branch. You shouldn't work directly in main for a few reasons: 
- if you mess up your code it is very difficult to return to a working version of the code
- you have much less freedom to experiment. If the main is public (in the case of software development) you can't really change/fix the code without messing up the code for everyone who uses it. 

You should always work in a different branch. and merge the branch to main often (some unit of work-time or progress; it is completely up to you).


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


