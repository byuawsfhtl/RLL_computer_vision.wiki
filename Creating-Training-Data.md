There are two different teams that can help us create training data, whether it be for HWR or for segmenting

## First Response Team:
Current team lead: Britton Davis: brittonpdavis.ed@gmail.com

Just send them instructions and some examples.

## Ghana:
They are good at labeling lots of data fast. 
1. Upload the images you need labeled to box - use this link and make a folder for your project  https://byu.app.box.com/folder/126115982901?s=mhes8u2ubpl5nl6qk037ehutdegefrbi (link no longer works, try another method)
2. Upload the jsons from label me of the labeled images (this requires labeling 3-10 images to give Ghana an example of how to label it properly)
If you need a review of how to use Labelme, you can ask anyone on my team who is working at the same time as you
3. Put a shareable link to it on this google doc https://docs.google.com/spreadsheets/d/1XCdqq25v2u2aEUF9GKRcCdsMHtXVAkCVQk0g7_A4JRc/edit?usp=sharing
4. Email Augustine and Ryan about the task kanboateng@gmail.com ryan@source-hive.com 

## How to Format Training Data for HWR Transcriptions
To have transcriptions for each image, we need a CSV with the image name and the transcription. To create this:
1. Save a list of all the images to be transcribed to a CSV.
2. Create an empty column for the transcription by inserting a comma after each file name. (You can use the sed command or python for this.)
3. Upload the CSV to Google Drive. Put the images in a place that is accessible to whomever will be transcribing it. 
4. Send to Rapid Response Team or Ghana. 

## Labelme
This is just some paths and commands to get the program up and running.
1. Activate the environment by running: `V:\FHSS-JoePriceResearch\papers\current\tree_growth\US\Skagit\skagit_obits\1_Layout_Parser_Code\Miniconda\Scripts\activate labelme`
2. Run the program by running `python -m labelme`
3. Open up the directory that you images are in
4. Create polygons around regions of interest and give them proper titles
5. The csv's and images can then be used to train a model to do segmenting