#v1.1 release#
This is not a fork of tesseract, but a Java wrapper around tesseract. If OCR is not performed well, you should report it on the original tesseract project. Having said that, this Java wrapper would read all images present in an input folder, perform OCR on each of the images, and dump OCR output of each image in an output text file, with file name as delimiter.

Input images would be read in the order of 'last modified timestamp' of the file.

Unfortunately I assume that you can executed a Maven project which this is. Tesseract dependencies are added, and you should download the desired OCR training data in the tesseract data folder said in 'input-do-not-del.properties' file. Currently this file has paths of my local system, please update them to reflect yours.

Next versions of releses would be much user friendly, and I'll have to get there yet.
