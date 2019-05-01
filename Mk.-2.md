**Attempt to improve Mk. 1 to process sample archival data**

# Primary Revisions from Mk. 1 #
* Image editing step deseriable
  * Refined preservation of indentation / space counting
* "Clustering" overhaul due to multi-leveled lines
* Consideration of potential switch / usage to Python from Java
* Improve OCR or create common error patcher

# Project Plan #
## I. File Conversion ##
Break large PDF files of Archival Data (Inventories, Descriptions, Listings) to smaller series of images to allow the OCR string to fit

## II. Clean File ##
Reduce the background noise in images for accurate scanning

## III. Scan ##
Scan the image and extract the text and create a text file

## IV. Clean Text ##
Split the string down to individual lines, then separate on spacing from left

## V. Extract Prompt ##
Construct a depth structure based off of prompt
* Considered creating a program to tag the beginning of the type space to keep the white space

## VI. Data Categorization ##
Categorize the data

## VII. Reassemble Data ##
Create a CSV or Excel file with the processed data

# Problem #
* White space does not preserve correctly when scanning the text horizontally using Tesseract