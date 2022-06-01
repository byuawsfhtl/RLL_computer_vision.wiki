# Train a Model: No Rows and Columns
## When to train a model without rows and columns
If the records being segmented only need a specific field and the record only contains the information for one person, then there is a very good chance you will want to use this tutorial in order to train your model. Death Records or Birth Certificates are examples of records that will often use this tutorial.
 
If the records being segmented are in a grid format, such as census records, please refer to the other tutorial in order to train a model to segment those records. 
 
Because a lot of the steps are similar or the same, there is a lot of crossover between the two tutorials

## Using Detectron 2 via Jupyter Notebook and Google Colab

 
One of the benefits of using Jupyter Notebook and Google Colab is that it helps us visualize how our model is doing. You may want to make a copy of the following Jupyter Notebook and modify it for the project you are working on.
Detectron2 Model Base Code
https://colab.research.google.com/drive/1-p5UCcTr1Au4TrDiORM986PxGLMA6PrV?usp=sharing
 
(Click on the link and select "File", "Save a copy in Drive" at the top left corner)

Brazil Segmentation Code (A bit outdated, but helpful to look at if you are working with multiple classes)
https://colab.research.google.com/drive/1wXYtnG9XDUkYlurG3Zv5KFM5Nn9tQ0fY?usp=sharing

# Step 1: Load Labeled Images to Google Drive
You can either zip the folder containing the labeled images and then transfer them over to Google Drive, or you can transfer the uncompressed directory. You can do this by selecting "New", "Upload Folder" in the top left corner of your Google Drive.

# Step 2: Open and Modify Code
Go to your Google Drive and select "Copy of Record_Linking_Lab_Detectron2_Tutorial.ipynb" (or whatever your script is named). Afterwards, select "Google Colaboratory" under "Connected apps". This should open up the script. (If you do not see "Google Colaboratory" under "Connected apps", try opening Google Colab by clicking one of the original models from the links above, and then trying again with your copy.)

Following this, you can modify the code. Examples will be given of areas where modifications should be made
# Change the name of code
Click on title in the top left corner and type in the new name you would like.
# Enter the proper location on images and rename other variables

**Before:**

![1](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/1.jpg?raw=true)

**After:**

![2](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/2.jpg?raw=true)

**Before:**

![3](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/3.jpg?raw=true)

**After:**

![4](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/4.jpg?raw=true)

**Before:**

![5](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/5.jpg?raw=true)

**After:**

![6](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/6.jpg?raw=true)

**Before:**

![7](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/7.jpg?raw=true)

**After:**

![8](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/8.jpg?raw=true)

## If your data set has multiple classes, you will need to make some additional changes
**Before:**

![9](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/9.jpg?raw=true)

**After:**

**(I personally would keep the BASE_LR the same as the original 0.0025 instead of 0.02)**

![10](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/10.jpg?raw=true)

**Before:**

![11](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/11.jpg?raw=true)

**After:**

![12](https://raw.githubusercontent.com/Record-Linking-Lab/computer-vision/main/Wiki/train%20a%20model%20no%20rows%20and%20cols/12.jpg?raw=true)

# Step 3: Run the code