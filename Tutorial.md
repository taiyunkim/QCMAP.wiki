# Table of Contents


<!-- TOC START min:1 max:3 link:true update:true -->
- [Table of Contents](#table-of-contents)
- [1. QCMAP](#1-qcmap)
  - [1.1 Demo](#11-demo)
  - [1.2 Uploading files](#12-uploading-files)
  - [1.3 Adding Comments](#13-adding-comments)
  - [1.4 Editing comments](#14-editing-comments)
  - [1.5 Analysis](#15-analysis)
  - [1.6 Comparisons](#16-comparisons)
- [2. Predictions](#2-predictions)
- [3. Database](#3-database)

<!-- TOC END -->



# 1. QCMAP

Go to <a href="http://shiny.maths.usyd.edu.au/QCMAP/">QCMAP</a> and click `HeLa` tab.

## 1.1 Demo
This is for using demo files in the application

1. Check the box next to `Try with demo files`
2. Choose a file from the list in `Demo files` and wait for the plots to be generated

## 1.2 Uploading files

1. Make sure `Try with demo files` is unchecked
2. From the `HeLa` tab, click the `Browse` button
3. Select the input files and wait for the plots to be generated

## 1.3 Adding Comments


1. Click ADD comment at the bottom right corner of the bar plot
2. Select the instrument where your comment is to be placed
2. Choose the Date and time you wish the comment to be marked
3. Choose a colour of the comment marker
4. Summarise/note your comment.
5. Click submit and the marker will be shown on bar plot.
6. Hover over the marker to read the comments.

## 1.4 Editing comments

1. Click EDIT comment at the bottom right corner of the bar plot
2. Locate the row where the comment you wish to edit
3. Double click the cell you wish to change
4. Change the details as you wish. If toggle option is shown, choose one of the available options
5. Click Save

## 1.5 Analysis

![alt text](https://github.com/taiyunkim/QCMAP/blob/master/documents/main_screenshots.png)

You can hover over the bars on the bar plot to observe the 'Peptide Sequences Identified' values and sample names of the bar.

The variables are shown as box plot below the bar plots. By clicking one of the bars on bar plot, green markers for each feature of selected sample will be placed on the box plot. Additionally quality score of the selected sample is shown just below the bar plot.

## 1.6 Comparisons

A plot of all instrument performance is shown in the **Comparisons** tab. The boxplot grouped by each feature compares differences in the average and variability of each features among instruments.


# 2. Predictions

The **Prediction** tab allows user to upload their own datasets from other biological samples to check the quality. An example 'Mouse brain sample' is available for demonstration.

To test your sample,

1. Upload the files from the side bar
2. Plots similar to below will be shown.

![alt text](https://github.com/taiyunkim/QCMAP/blob/master/documents/mouse_brain_sample_screenshots.png)

# 3. Database

1. Write the name of the database, names of all instrument that matches to the name of the samples (filename) and upload the zipped files (The names of all instruments should be consistene with the filenames of the samples).
2. Click "Create" button

**Note:** Make sure the names of the instrument matches the filename. The names you write down will be used to separate/identify files to corresponding instruments.
