# Intro
OCR (Optical Character Recognition) is used on printed characters, where HWR (Hand-Writing Recognition) is used on handwriting. 

# Option 1: Google Colab
[/colab.research.google.com/drive/1blzHW256dY6RyhPKE_qCc4SpKWg874x3?usp=sharing](https://colab.research.google.com/drive/1blzHW256dY6RyhPKE_qCc4SpKWg874x3?usp=sharing)
 
Essentially all that needs to be done here is to change the file path to the file in google drive where your pictures have been uploaded. The csv files will save in that same folder.

# Option 2: Lab or Remote Desktop
Start the environment
First, we need to enter the correct python environment. Do this by running the command prompt, and typing in the following:

**THE R DRIVE IS NO LONGER IN USE; USE THE V DRIVE**
```
R:
cd JoePriceResearch\Python\Miniconda\Scripts
activate ml_rec_env
spyder
```

You will need to click through an error message, but have no fear, spyder will load shortly after. 
Within spyder, navigate to: V:\FHSS-JoePriceResearch\data\ocr and open the ocr text file.

You will need to replace the first file path with the location of the images you will be using. The second file path will stay the same- that is the location of the tesseract program used to read the images.
 
This code needs to be changed quite a bit depending on what kind of image you are dealing with. For example, the way it is set up right now is meant for a record with 13 vertical entries, like a census. It crops the image into the 13 pieces and reads each one individually. It also is set up to find the last number on each line and remove any characters after that number. This can be useful for columns of a record that always end in a number, such as a date. You will need to do quite a bit of customization for your project.
