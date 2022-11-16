# Train a Segmentation Model
We use Detectron2 to learn from the training data we create to be able to predict where the labeled things are in new images. We typically use Detectron2 on Google Colab, and move the trained model onto the BYU supercomputer.

# Make Training Data 
We use a program called Labelme that allows us to label images into different sections. It saves the coordinates of the different labeled elements in the images. This often gets outsourced to the Ghana team. However, it is important to know the basics as we occasionally need to make corrections. We will also sometimes do this ourselves due to time constraints. 

# Running Segmentation
We typically use environments running Detectron2 on the BYU supercomputer to segment images before we run HWR on them.

# Handwriting Recognition (HWR) / Optical Character Recognition (OCR)
We then use Machine Learning to do HWR of the segments we get from Detectron2 if they are handwritten, or OCR if the record is printed. A portion of this is done by the Denmark team. However, we often take part in creating training data by indexing the data that will be used to train the model.

# How to access the remote desktop / lab computers
You will need to get approval from Dr. Price to be able to have access to the remote desktop/ lab computers. Send him an email with your netID and he should be able to get you access. When getting access to the remote desktop for the first time:
1. Under the start bar search for "Remote Desktop Connection" and open the app. 
2. Press "show options" and under Computer enter "fhss-computeserver". Under User Name enter BYU\your_netid
3. Click "Advanced" on the menu bar and then "Settings"
4. Check the box labeled "Use these RD gateway server settings" and under Server Name enter "[rdgw.byu.edu](http://rdgw.byu.edu/)" Uncheck the box that says "Bypass RD server gateway for local addresses"
5. Click "OK" and then "Connect" 
6. In the new window enter BYU\your_netid under username and your BYU password under password
7. CHECK YOUR PHONE FOR A DUO PUSH. If you wait too long to approve the duo request the connection will fail and it won't say why. 
8. Enter your BYU password one more time

Congratulations, you've connected! If, after approving the DUO request and entering your password the last time, you get a message that says "The connection failed because you are not an authorized user" double check with Dr. Price to get yourself added to the remote desktop.

If issues continue to persist go to [fhsscomputing.byu.edu](http://fhsscomputing.byu.edu/) and submit a help request.

After logging on the first time, you will simply need to select "Remote Desktop Connection" and select "fhss-computeserver" from the list of computers.  Hit connect, approve the duo request, and you should be good.

# Some training videos
These videos are from past instructional zoom meetings. They may be helpful in figuring out how different parts of the lab work. You can also find various resources for coding help in the [Supplementary Coding Resources](https://github.com/Record-Linking-Lab/computer-vision/wiki/Supplementary-Coding-Resources) page in this wiki.

https://byu.zoom.us/rec/share/6ku7w8nkh0tsxNQCq2aZHft5s2vTOoEhXSZVFQmoNlWP3NEzyhNhOtfKwLXSXKo-.-f2VYVWnfzV2aND-
Passcode: k=4C6+Nu
 
https://byu.zoom.us/rec/share/st6f7PU56qdROPAFBCpNrlYazsE2vN1kMbBOYKtf8CiGe9p9_cCgEoZ8yPKdqowm.45TyIdvINlsWLl-u
Passcode: T%Z1R97v
 
 
https://byu.zoom.us/rec/play/boLlB7CZP0Lx42D51lr562X9rCjTR3u_nrFHvJMfdPnIHe2SYVrCwRQ4_OuG4Mv12-WQ2pc7FwcAUzVM.D3aJ4vWLU3IBF5xl?continueMode=true&_x_zm_rtaid=JrqM1lAkROWyQHaosIHEyQ.1631649392590.c4367a2b8682ea28c1929b2ba4d39080&_x_zm_rhtaid=840
No Passcode
