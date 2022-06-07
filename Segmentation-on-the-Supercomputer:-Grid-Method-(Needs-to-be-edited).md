# A note on segmentation

 
Depending on the type of segmentation you are doing, the process changes. This method should be used on records that are in a grid format, such as census records.
 
If segmenting records that are not in a grid format, such as death records or birth certificates, look at the "Segmentation on the Supercomputer: No Rows and Columns"
 
There is a lot of crossover between the processes however, so much of this information will be repeated.

# Creating an environment that can run Detectron2
There are existing environments that should be able to run Detectron2. 

## Environments that can run Detectron2
/fsl_groups/fslg_census/compute/projects/segment_env

/fsl_groups/fslg_death/compute/new_death_env

/fsl_groups/fslg_census/compute/envs/census_box_env
 
If activating these environments do not work, or a new environment is needed, the steps below should help you create a new environment.
 
## Creating an enviroment
_module load python/3.8_
 
_virtualenv env_name_
 
You can activate your environment by running the following line of code:

_source env_name/bin/activate_

## Downloading packages for Detectron2
After activating your environment, you can begin downloading packages. Start by running the following pip commands to download the following packages:

_pip install torch==1.7_
 
_pip install torchvision==0.8.2_
 
_pip install opencv-python_
 
(There may be some other packages that need to be installed, but that will be a trial and error process. This should hopefully be sufficient. If there are other packages that need to be downloaded, it will be updated here.)
 
Go to the following link and copy and paste the code that matches the requirements in order to download Detectron2 (It should be torch 1.7 and CUDA 10.1)
https://detectron2.readthedocs.io/en/latest/tutorials/install.html#install-pre-built-detectron2-linux-only
 
To check your CUDA:
```
python
import torch
torch.version.cuda
exit()
``` 
 
After following all of these steps, your environment should be able to run Detectron2. If there are additional packages you need, activate your environment and download the necessary packages into it (most likely by using pip).

# Create Necessary Directories
## Create necessary directories
You will need to make the proper directories to hold the images, weights, scripts, etc. before starting the project.
 
You can easily make these directories by using the mkdir command:

_mkdir dir_name_
 
Example: `mkdir new_project_directory`

In order to have all the proper directories:
1. Make a general project directory (i.e. ohio_death_3). Make sure you are already in the directory that you want the general project directory to be sorted into (i.e. fslgroups/fslg_death/compute/projects/ohio_death_3)
2. Within the general project directory make an images directory, and a bounding boxes directory (i.e. ohio_death_3/imgs, ohio_death_3/bounding_boxes) Our script for the grid segmentation does not currently write out coordinate points, but we will want this functionality in the future, so we will want to still create this directory
3. Within the images directory make an original images directory and a segmented images directory (i.e. ohio_death_3/imgs/orig, ohio_death_3/imgs/segmented)
4. (Optional) Within the original images directory make a decompressed and compressed directories (i.e. ohio_death_3/imgs/orig/decompressed, ohio_death_3/imgs/orig/compressed)
5. (Optional) Within the segmented images directory make a snippets directory (i.e. ohio_death_3/imgs/segmented/snippets) Many of the scripts assume that this snippets directory is created, so it may be a good idea to create this directory

# Create Necessary Scripts

 
You'll need to make copies of, and modify the following scripts to use the proper directories.
* album_labels.txt (does not need to be modified)
* snippet_mkdir_census.py and restructure.py
* segment_census.sh - edit the paths indicated
* A .py file that segments the images - This file is the segmenting code from Colab, with the edits you have made. You can download it from Colab and comment out the beginning that trains the model or edit the sample given below. Be sure to change the file paths to directories in the supercomputer.

Some examples of what your scripts might look like after editing end:
* census_1870_segment.py (example of project_segment.py)
* census_1870_segment.sh (example of segment.sh)
# TODO: EDIT THIS PARAGRAPH
These files can be found in the Files section in Microsoft Teams, in the segmentation folder. You can download them by clicking on the three dots next to the name of the file. You can also view the file by clicking on its name. 

Alternatively, you can use the cp command on the supercomputer to copy an existing file to a new location. You can also copy existing files to use as a base, and then edit them on the supercomputer.
cp location/of_old_file/filename.end location/you_want/
Example: `cp ./album_labels.txt ../../data/texas`

This may be an easier option.
 
The majority of modifications to the scripts will be adjusting for proper filepaths and adjusting for proper number of classes. (The changes made will be similar to the changes that will be made to the Google Colab scripts)

# Move Files Over
You will now want to start making sure you have all of the proper scripts, weights, etc. in your directories.
 
You can move your files over from the home desktop you are using by using the scp command:

_scp filename.end username@ssh.rc.byu.edu:/fslhome/username/fsl_groups/fslg_groupname/compute/desired_location/of_file_

Example: `scp segmentation.py login@ssh.rc.byu.edu:~/fsl_groups/fslg_death/compute/projects/ohio_death_3`

You will need to enter your password and a duo authentification number every time you move something over to the supercomputer.
 
Alternatively, you can create new files on the supercomputer by using the touch command and then copying and pasting the modified script using a text editor like nano or vim.

_touch my_script.py_

_nano my_script.py_

Example: `nano new_segmentation.py`

Your general project directory should contain: your images directory, your bounding boxes directory, album_labels.txt, your version of segment.sh, your version of project_segment.py, and your weights that you trained.

Your images directory should contain: your original images directory, your segmented images directory, directory_prep.py or your snippet_mkdir.py and your resturcture_year.py.

You should move your images you are running segmentation on to either your original images directory or the decompressed images directory. Depending on what project you are doing images could be stored in different locations, so be sure to know where to find the images you need to move over. (If you already have created weights for segmentation, you likely know the location of the images and have probably moved some, if not all of them over.)

Your snippets will either be held within your segmented images directory or the snippets directory within it. (These won't appear until a few more steps are completed.)

Example file structure:
```
project
-- album_labels.txt
-- bounding boxes
-- -- box1
-- -- box2
...
-- imgs
-- -- directory_prep.py
-- -- restructure_year.py
-- -- orig
-- -- -- pic1.jpg
-- -- -- pic2.jpg
...
-- -- segmented
-- -- -- snippets
-- -- -- -- snip1.jpg
-- -- -- -- snip2.jpg
...
```

# Segmentation
**If all the images are in the same folder**, and the census contains a large number of rows and columns, you will likely want to split the images into smaller sub directories for file management purposes. One way this can be done is by modifying the restructure.py script to create subdirectories and moving the images into them.
 
After creating these subdirectories, run directory_prep.py or restructure_year.py and snippet_mkdir.py on the directory holding the images you will be segmenting

_python directory_prep.py directory_name - Runs directory_prep.py on the given directory_

_python directory_prep.py 18 - Runs directory_prep.py on directory 18_

This will create more subdirectories so that multiple images can be processed and segmented simultaneously, speeding up the process.
 
Next, run your version of segment_census.sh on the directory of images you want to segment by using a sbatch command

_sbatch segment_census.sh image_directory - Runs segment_census.sh on all images in the given directory_

_sbatch segment_census.sh 18 - Runs segment_census.sh on all images in directory 18_

This sbatch command will activate your environment and then run your python segmentation script on all of the subdirectories created by directory_prep.py simultaneously
 
Continue this process until you have run the script on all directories containing the images you need segmented.
You can check on the progress of the segmentation
1. squeue -u your_username
2. check one of the slurm files by vim slurm-12345678_100.out (change to the appropriate numbers of the files you want to check)
Often times, you will not have enough filespace to run segmentation on every directory you need. You will need to compress (and remove) files that you have completed segmentation for. This is covered in more detail in the next section.

# General File Management

 
Because the supercomputer has a limited amount of space, we often will be decompressing and compressing files to make sure we have enough room to run segmentation. After segmenting a folder, you will want to compress it (and then remove the old files) immediately afterwards in order to conserve space on the supercomputer.
 
To compress:

_tar -cvf new_filename.tar directory_to_compress_

To decompress:

_tar -xvf compressed_file.tar_

Check filespace:

_fslquota_