# BYU Handwriting recognition model Video
[Tutorial](https://youtu.be/RoyFWSzftfI)

# Train a Segmentation Model
We use Detectron2 to learn from the training data we create to be able to predict where the labeled things are in new images. We typically use Detectron2 on Google Colab, and move the trained model onto the BYU supercomputer.

# Make Training Data 
We use a program called Labelme that allows us to label images into different sections. It saves the coordinates of the different labeled elements in the images. This often gets outsourced to the Ghana team. However, it is important to know the basics as we occasionally need to make corrections. We will also sometimes do this ourselves due to time constraints. 

# Running Segmentation
We typically use environments running Detectron2 on the BYU supercomputer to segment images before we run HWR on them.

# Handwriting Recognition (HWR) / Optical Character Recognition (OCR)
We then use Machine Learning to do HWR of the segments we get from Detectron2 if they are handwritten, or OCR if the record is printed. A portion of this is done by the Denmark team. However, we often take part in creating training data by indexing the data that will be used to train the model.

# How to access the remote desktop / lab computers
See the [wiki article](https://github.com/Record-Linking-Lab/computer-vision/wiki/Remote-Desktop) for how to get that connection setup.

# Some training videos
These videos are from past instructional zoom meetings. They may be helpful in figuring out how different parts of the lab work. You can also find various resources for coding help in the [Supplementary Coding Resources](https://github.com/Record-Linking-Lab/computer-vision/wiki/Supplementary-Coding-Resources) page in this wiki.

https://byu.zoom.us/rec/share/6ku7w8nkh0tsxNQCq2aZHft5s2vTOoEhXSZVFQmoNlWP3NEzyhNhOtfKwLXSXKo-.-f2VYVWnfzV2aND-
Passcode: k=4C6+Nu
 
https://byu.zoom.us/rec/share/st6f7PU56qdROPAFBCpNrlYazsE2vN1kMbBOYKtf8CiGe9p9_cCgEoZ8yPKdqowm.45TyIdvINlsWLl-u
Passcode: T%Z1R97v
 
 
https://byu.zoom.us/rec/play/boLlB7CZP0Lx42D51lr562X9rCjTR3u_nrFHvJMfdPnIHe2SYVrCwRQ4_OuG4Mv12-WQ2pc7FwcAUzVM.D3aJ4vWLU3IBF5xl?continueMode=true&_x_zm_rtaid=JrqM1lAkROWyQHaosIHEyQ.1631649392590.c4367a2b8682ea28c1929b2ba4d39080&_x_zm_rhtaid=840
No Passcode

