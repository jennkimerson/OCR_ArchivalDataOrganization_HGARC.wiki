# Mk. 1 #
The initial approach we attempted to process archival data

## Project Plan ##
* Find document
* Ghost4J: PDF -> Series of images
* Tesseract OCR: Images[] -> String[] (regarding whitespace)
* Split String into String[] by "\n"
* Mill through the entire list and sort things into a new arrat cluster[] based on the #spaces from left line until words (this somewhat works)
* Prompt user for categories
* Make and arrange Excel spreadsheet based on cluster[]

## Problems: ##
* Inaccurate text conversion due to white space deletions
  * Indentations mark categories of the source, thus curicial in archival data organization
