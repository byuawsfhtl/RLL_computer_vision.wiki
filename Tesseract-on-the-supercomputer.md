**This page has moved to [OCR](https://github.com/Record-Linking-Lab/computer-vision/wiki/OCR/_edit#tesseract-on-the-supercomputer) and will be deleted soon**

# Tesseract
This is a really popular OCR (optical character recognition) engine. It works on images of printed text. Tesseract will also do a small amount of segmentation for predictable formats.

## Setup
To use tesseract, you'll need to run the following
```
module load tesseract
```
If this doesn't work for you, try running these lines before loading the module
```
module restore
export MODULEPATH="$MODULEPATH:/nobackup/scratch/grp/fslg_JoePriceResearch/tools/modulefiles"
module save
```

## Running tesseract
The basic run format of tesseract is:
```
tesseract input output [options]
```
Where:
 - *input* is either "stdin" or a file name
 - *output* is either "stdout" or a file name (without a file extension)
 - *options* are an optional list of space separated modifiers (see below)

## Examples
`tesseract test.jpg stdout` will extract the text from test.jpg and print the results to the terminal.

`tesseract test.jpg outFile` will extract the text from test.jpg and save the results in outFile.txt (a text file is the default output; options can change this).

## Options

| option | description |
| --- | --- |
| --psm *num* | Specify page segmentation mode |
| --user-words *path* | Specify a custom dictionary to use |
| --user-patterns *path* | Specify a custom pattern list to use |
| --dpi *value* | Specify the DPI for an image |
| -l *language* | Specify the language |
| --list-langs | List available languages |

Segmentation modes
| mode | meaning |
| --- | --- |
| 0 | Orientation and script detection (OSD) only.
| 1 | Automatic page segmentation with OSD.
| 2 | (not implemented)
| 3 | Fully automatic page segmentation, but no OSD. (Default)
| 4 | Assume a single column of text of variable sizes.
| 5 | Assume a single uniform block of vertically aligned text.
| 6 | Assume a single uniform block of text.
| 7 | Treat the image as a single text line.
| 8 | Treat the image as a single word.
| 9 | Treat the image as a single word in a circle.
| 10 | Treat the image as a single character.
| 11 | Sparse text. Find as much text as possible in no particular order.
| 12 | Sparse text with OSD.
| 13 | Raw line. Treat the image as a single text line, bypassing hacks that are Tesseract-specific.

## Troubleshooting
If there are issues with loading the module or creating the module, you can always run the executable directly. 
```
~/fsl_groups/fslg_JoePriceResearch/compute/tools/tesseract/5.2.0/bin/tesseract
```

You can also create an alias for the long command:
```
alias tesseract="~/fsl_groups/fslg_JoePriceResearch/compute/tools/tesseract/5.2.0/bin/tesseract"
```

If there are other issues, reach out on slack.

## Additional resources
Tesseract has a good [documentation page](https://tesseract-ocr.github.io/tessdoc/) that dive into how to create user word files, user pattern files, more troubleshooting, etc.