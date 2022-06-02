# Creating a supercomputer account

 
Before you will be able to access the supercomputer  you will need to create an account. This can be done at:

https://rc.byu.edu/

After following the link click request an account in the top right corner. Agree to the various terms and conditions and fill out the application.

When asked for a sponsor in the application you should use: jpp6 (Joe Price)

When asked about justification, main points to include are that you need to use the supercomputer’s GPU’s for image segmentation and handwriting recognition, and that you are a part of Dr. Price’s Computer Vision research team. My original justification was:

“I am working on the computer vision team for Dr. Joe Price's research group. I'll need access to the fslg_census, fslg_handwriting, and fslg_death groups. I will mainly be using Python to do image segmentation and handwriting recognition. I'll need access to GPUs on occasion, maybe 12GB of VRAM if that's available.”

Yours does not need to be this specific.

You will likely want access to the following file sharing groups:

> fslg_census

> fslg_census1940

> fslg_death

> fslg_handwriting

> fslg_JoePriceResearch 

After completing the form, Dr. Price will give approval which should give you access to the supercomputer.

(There are a few other steps once you’ve been approved, including setting up Duo for your supercomputer account. I don’t quite remember the steps following approval, but it should hopefully be fairly straightforward)

# Logging onto and navigating the supercomputer

 
Typically, I do my work on the supercomputer through the command line.

If you are using Windows you will want to open the command prompt. If using Mac or Linux you will want to open the terminal.

In the terminal type in:

ssh your_username@ssh.rc.byu.edu

your_username is your supercomputer account, but will most likely be your BYU net id

You will be prompted to type in your password and a duo verification code. When typing in these passwords, you will not see characters pop up on the screen. This is normal. Type in your password and hit enter. You should now be in the supercomputer.

The layout of the supercomputer is comprised of a series of directories and subdirectories (essentially folders that contain files and other folders)

To navigate the supercomputer (or really do anything on it), you type in commands into the terminal

Useful Navigation Commands:

_pwd – prints your current location in the supercomputer_

_ls – lists everything contained in the directory (files and subdirectories. I typically remember this by remembering that ls stands for list stuff)_

* ls - lists everything in your current directory

* ls fslg_groups – lists everything contained in the subdirectory fslg_census

_cd path/to/subdirectory – Moves into a subdirectory_

* cd – moves you to the home directory (a good command if you get lost)

* cd fslg_groups – moves you into the fslg_groups directory

* cd fsl_groups/fslg_census/compute/projects – moves you into the projects directory, a subdirectory of compute (which is a subdirectory of fslg_census, etc.)

* cd .. – moves you out of the subdirectory you are currently in

* cd ../.. – moves you out of two subdirectories

* cd ../../fslg_census1940 – moves you out of two subdirectories and into fslg_census1940

* cd ./compute/projects – moves you into the projects directory from your current directory. The . is not necessary when normally navigating the supercomputer, but may be needed in python or sbatch scripts

Knowing how to use cd is essential to navigating the supercomputer. pwd and ls are good at figuring out where you are at and where you need to go

Often the first command you will do on the supercomputer is cd fslg_groups and then moving to whatever location the files for your task is in.

# Creating, editing, copying, moving, or deleting a script/file/directory

## Creating

Different methods are used to create files and directories

_touch filename – create a file_

* touch segmentation.py – creates a python script called segmentation.py

* touch run_segmentation.sh – creates an sh script called run_segmentation.sh

_mkdir directoryname – create a directory_

* mkdir 1920_census_train – creates a directory named 1920_census_train

## Editing

There are a variety of text editors that can be used to edit a file once it has been created (or immediately after it is created). The two most common are nano and vim.

### Nano

Nano seems to be the easier of the two. It also contains instructions on how to use it at the bottom of the terminal after it is open.

_nano filename – opens a file in nano to be edited_

* nano segmentation.py – opens segmentation.py in nano

In nano, ^ is equivalent to the Ctrl button on your keyboard

* ^X – ctrl + x (allows you to exit nano)

Because the nano commands are listed at the bottom of terminal when opened (and because I am not as familiar with nano), I will not list the remainder of the nano commands here.

### Vim

The other commonly used text editor is vim. It can be a bit strange (or frustrating) to get used to at first, but it has its benefits

_vim filename  - opens a file in vim to be edited_

* vim run_segmentation.sh – opens run_segmentation.sh in vim

Vim requires that you type in letters or combinations of letters in order to edit and save files. If you are unable to type in commands, press Esc to be able to type vim commands

* i – allows you to edit the text of the file (Pressing it again changes it to a replace functionality when typing. Press i again in order to go back to inserting text)

* :q! – quit out of vim (without saving)

* :wq – save the file and quit out of vim

* Shift + G – skip to the bottom of the script

There are many other nifty commands in vim (which you can look up online), but these are the most important ones

### Copying

_cp filename name_of_copy – makes a copy of a file with a new name (in the same directory)_

* cp segmentation.py new_segmentation.py – makes a copy of segmentation.py called new_segmentation.py

_cp filename filepath/of/copy – makes a copy of the file in the location given_

* cp segmentation.py ../../projects/census_scripts – makes a copy of segmentation.py in the census_scripts directory

_cp filename filepath/of/copy/name_of_copy – makes a copy of the file in the location given_

* cp segmentation.py ../../projects/census_scripts/new_segmentation.py – makes a copy of segmentation.py in the census_scripts directory called new_segmentation.py

In order to run cp commands with a directory, you need to include –r, -R, or --recursive (copy directories recursively)

* cp –r census_scripts census_scripts_copy – makes a copy of the directory census_scripts called census_scripts_copy

### Moving

_mv filename filepath/for/move – moves filename to the designated filepath (Works the same for directories)_

* mv segmentation.py ../../projects/census_scripts – moves segmentation.py to the census_scripts directory

mv can also be used to rename files (and directories) if the filename (or directory) does not exist

_mv filename new_filename_

* mv segmentation.py better_segmentation.py – renames segmentation.py to better_segmentation.py

### Deleting

_rm filename – deletes the file_

* rm segmentation.py – deletes segmentation.py

_rm –r directoryname – deletes the directory and all files in it_

* rm –r census_scripts – deletes census_scripts and all files in it

## Creating and using environments

 
An environment gives you a sandbox that allows you to download packages and use them on the supercomputer without downloading it everywhere on the supercomputer. It allows you to download packages while removing the risk of breaking something somewhere else.

Because we do not have download permissions for the entire supercomputer, we must use an environment to use any packages that are not on the supercomputer.

It is typically easiest to copy an environment that already contains the packages you need (or alternatively, just run that enviroment). The environment is in the form of a directory, so the process of copying the environment is the same

_cp –R env_name new_env_copy_

* cp –R census_env ../projects/census_env_copy – makes a copy of census_env named census_env_copy in the projects directory

To create an environment, move into the directory where you would like the environment and type the following commands:

_module load python/3.8 – allows python3 to be the base language to be used in your environment_

_virtualenv env_name – Creates a virtual environment_

* module load python/3.8

* virtualenv segment_env – Creates a virtual environment named segment_env

In order to active (open) your enviroment, move to the directory where your enviroment is locate then use the following command:

_source env_name/bin/activate – opens your environment_

* source segment_env/bin/activate opens environment segment_env

To install python packages into python, uses the pip command:

_pip install package_name – installs a package into your library_

* pip install pandas – installs the pandas package into your library

* pip install torch==1.8 – installs the torch version 1.8 package into your library

The process of installing detectron2 and some related packages is a bit more complicated, but should be covered in other pipeline documents.

If you ever want to exit your environment, simply use the command:

_deactivate – Exit the environment you are currently in_

Deleting an environment follows the same process as removing a directory:

_rm –r env_name – deletes the enviroment_

* rm –r segment_env – deletes the enviroment segment_env

(Conda environments require a slightly different process to create and use. At this point, it is not likely that you will need to use them, but if the situation arises, a few Google searches should give enough direction to figure it out.)

## Running basic scripts