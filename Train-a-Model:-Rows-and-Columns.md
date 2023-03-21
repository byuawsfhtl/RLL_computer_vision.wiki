## When to train a model with rows and columns
If the records being segmented are in a grid format or contain information for lots of people then there is a very good chance you will want to use this tutorial in order to train your model. Census Records are examples of records that will often use this tutorial.
 
If the records being segmented only contains the information for one person, such as death records, please refer to the other tutorial in order to train a model to segment those records. 
 
Because a lot of the steps are similar or the same, there is a lot of crossover between the two tutorials

## Segmenting Part Needs to be edited: Using Detectron2 On GoogleColab Via Jupyter Notebook
One of the benefits of using Jupyter Notebook and Google Colab is that it helps us visualize how our model is doing. You may want to make a copy of the following Jupyter Notebook and modify it for the project you are working on.
Detectron2 Grid Model Base Code
~https://colab.research.google.com/drive/1pKUldyaq9FiH25LDJXQLeHEVJVhqzWBP?usp=sharing~

https://colab.research.google.com/drive/17GtCt0uinU5sm0fE1YdsxpdKvahfkYEm?usp=sharing
 
(Click on the link and select "File", "Save a copy in Drive" at the top left corner)

# Step 1: Load Labeled Images to Google Drive
You can either zip the folder containing the labeled images and then transfer them over to Google Drive, or you can transfer the uncompressed directory. You can do this by selecting "New", "Upload Folder" in the top left corner of your Google Drive.

# Step 2: Open and Modify Code
Go to your Google Drive and select "Copy of Record_Linking_Lab_Detectron2_Tutorial.ipynb" (or whatever your script is named). Afterwards, select "Google Colaboratory" under "Connected apps". This should open up the script. (If you do not see "Google Colaboratory" under "Connected apps", try opening Google Colab by clicking one of the original models from the links above, and then trying again with your copy.)
Following this, you can modify the code. Examples will be given of areas where modifications should be made

# Change the name of code
Click on title in the top left corner and type in the new name you would like.

# Enter the proper location on images and rename other variables
**Before:**
```# change these lines
project_dir = 'coloradoLandHWR'
image_relative_folder_path = 'row from full training'
```

**After:**
```# change these lines
project_dir = 'mexicoCensus'
image_relative_folder_path = 'images'
```

**Before:**
```##############################
### CHANGE THIS EVERY TIME ###
##############################
model:str = 'COCO-Detection/faster_rcnn_R_50_FPN_3x.yaml'  # can be COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x.yaml or COCO-Detection/faster_rcnn_R_50_FPN_3x.yaml; the faster one doesn't need a mask (some datasets don't have a mask)
num_classes:int = 1  # how many different boxes are there in your training data (if you have first name, last name, birth date => 3 classes)
```

**After:**
```##############################
### CHANGE THIS EVERY TIME ###
##############################
model:str = 'COCO-Detection/faster_rcnn_R_50_FPN_3x.yaml'  # can be COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x.yaml or COCO-Detection/faster_rcnn_R_50_FPN_3x.yaml; the faster one doesn't need a mask (some datasets don't have a mask)
num_classes:int = 5  # how many different boxes are there in your training data (if you have first name, last name, birth date => 3 classes)
```

# Step 3: Run the code
Run each segment of code in order by clicking the run button at the top left of each chunk. Wait until the code finishes running before starting the next chunk.
After running the second chunk of code, you will probably need to restart your runtime. This can be done by clicking "RESTART RUNTIME" at the bottom of the second chunk of code.
```WARNING: The following packages were previously imported in this runtime:
  [pydevd_plugins]
You must restart the runtime in order to use newly installed version.
[RESTART RUNTIME]
```
When mounting your drive, you'll need to sign in and allow Google Collab access to your drive. This allows you to read and write files directly from your online storage.

The block that runs the `labelme2coco.convert(labelme_folder, save_json_path)` statement tends to take a long time for large datasets. If it takes too long (30 minutes) stop that cell and rerun.

Some blocks will give you visual output. This allows you to gauge if the images are loading correctly, labeling is working, etc.

The chunk of code following the images is where we actually train the model. Depending on the size of your images and the number of images or classes, this chunk of code could take a few hours to finish. Do not let your computer fall asleep and maybe click around Google Colab a bit while this chunk of code is running. Otherwise, it might not finish executing.

Once the code is done running, continue to run the code until you finish the next set of visual output code. This shows you how well the segmenting did on the images.

# Step 4: Download the weights
 
Run the next two chunks of code to get some visualization on how the segmentation might look. (Keep in mind, this might be more accurate than what will be done on the supercomputer because you are running the model on your training dataset.) If you like how the model looks, you can download the weights for the model from the file section on the left side of Google Colab. Click the 3 dots to the left of "model_final.pth" and select download. This might take a while.

# Step 5: Create snippets on Google Colab
In the other tutorial, making snippets was optional. However, because the process of making snippets is much more complex with these records and there are still variables that you my need to change, you will want to run the code to ensure that the segmentation is working properly. Once you have this step correct, you will use this information in your supercomputer code.
 
Before running the code, you will need to create a folder in Google Drive for snippets to be saved to
 
There used to be code, but it tended to be overspecialized for each task. Here is an example. 

```# CODE THAT DOES THE SEGMENTATION
bad=[]
os.chdir("/content/drive/MyDrive/Colab Notebooks/Training/1940_census_CV_training") # CHANGE THIS
files = os.listdir()
sampleSize = 10 #delete this to run for all images
finalSampleSize = 0 #delete this to run for all images
for d in random.sample(files, sampleSize): # change to for d in files: to run on all files
    if d[-4:] == '.jpg':
        try:
            print("Segmenting", d)
            os.chdir("/content/drive/MyDrive/Colab Notebooks/Training/1940_census_CV_training") # CHANGE TO CORRECT FILEPATH
            im = cv2.imread(d)

    os.chdir("/content/drive/MyDrive/Colab Notebooks/Training/segments") # CHANGE THIS: path to snippets
    num_rows = 51                                                        # CHANGE THIS (if needed)

# ONLY RUN THIS CELL IF YOU HAVE TRAINED THE MODEL IN THIS SESSION
# Skip this cell if you trained the model in a previous session
cfg.MODEL.WEIGHTS = os.path.join(cfg.OUTPUT_DIR, "model_final.pth")

# ONLY RUN THIS CELL IF YOU HAVE ALREADY TRAINED THE MODEL AND HAVE UPLOADED IT TO YOU GOOGLE DRIVE
# Skip this cell if you trained the model in this session
# This cell creates the model from the final weights that were previously set
os.chdir(r"/content/drive/MyDrive/Colab Notebooks")
cfg = get_cfg()
cfg.merge_from_file(model_zoo.get_config_file("COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x.yaml"))
cfg.MODEL.ROI_HEADS.BATCH_SIZE_PER_IMAGE = 512

#This is the cleaned up code that segments properly
#When using this code, make sure you have the updated code for make_snippets and crop_image_from_box
#This code is to use on jpg images only. See a cell below for edits that allow it to run for both jp2 and jpg files

# CODE THAT DOES THE SEGMENTATION
bad=[]
os.chdir("/content/drive/MyDrive/Colab Notebooks/change_this/filepath_2_images") # CHANGE TO CORRECT FILEPATH
files = os.listdir()
sampleSize = 10 #delete this to run for all images
finalSampleSize = 0 #delete this to run for all images

# This is the same as the code from above, however it is tested/adapted to work with both jp2 files and jpg's
# CODE THAT DOES THE SEGMENTATION
bad =[]
os.chdir("/content/drive/MrDrive/Colab Notebooks/change_this/jpg_and_jp2_images") # CHANGE TO CORRECT FILEPATH
```

# Step 6: Move weights to the supercomputer
You will need to use a secure copy from your command line in order to move the weights over to the supercomputer. In the command line, move to the location of your weights, (probably downloads). Then use scp to copy over the weights
 
It will look something like this:
scp weights_name.pth username@ssh.rc.byu.edu:/fslhome/username/fsl_groups/fslg_groupname/compute/desired_location/of_weights
 
Example:

`scp death_weights.pth lojin@ssh.rc.byu.edu:~/fsl_groups/fslg_census/compute/projects`

You will need to enter your password and a duo authentification number every time you move something over to the supercomputer.
 
Congratulations! You have successfully trained a grid model