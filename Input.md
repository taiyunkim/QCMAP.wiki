

# Table of Contents

<!-- TOC START min:1 max:3 link:true update:true -->
- [Table of Contents](#table-of-contents)
- [1. Introduction](#1-introduction)
- [2. QCMAP](#2-qcmap)
  - [2.1 Input single MaxQuant batch](#21-input-single-maxquant-batch)
  - [2.2 Input multiple MaxQuant batch](#22-input-multiple-maxquant-batch)
- [3. Prediction](#3-prediction)
- [4. Database](#4-database)

<!-- TOC END -->


# 1. Introduction

The files we analyse for this QC application are text files generated from MaxQuant searches. These include:

<span name=filenames></span>
```
summary.txt
allPeptides.txt
msScans.txt
evidence.txt
```

**Note:** It is required for each sample names from MaxQuant is unique and contain date, instrument names for the application to recognise these details. The date must be in the form of YYYYMMDD and instrument abbreviation must be as defined by the database. Make sure that these details are separated by character `_`. E.g. `20180620_QECl_sample1` for sample that ran on 20th of June 2018 on instrument QE Classic.

# 2. QCMAP

This section describes file type/structure for input file in **QCMAP** tab of the application.

Given the structure of the MaxQuant output files as shown below,
where study1 and study2 are MaxQuant output folder (we will denote this as batch.)

```
.
├── study1
│   ├── Oxidation\ (M)Sites.txt
│   ├── aifMsms.txt
│   ├── allPeptides.txt
│   ├── evidence.txt
│   ├── libraryMatch.txt
│   ├── matchedFeatures.txt
│   ├── modificationSpecificPeptides.txt
│   ├── ms3Scans.txt
│   ├── msScans.txt
│   ├── msms.txt
│   ├── msmsScans.txt
│   ├── mzRange.txt
│   ├── parameters.txt
│   ├── peptides.txt
│   ├── proteinGroups.txt
│   ├── summary.txt
│   └── tables.pdf
└── study2
    ├── Oxidation\ (M)Sites.txt
    ├── aifMsms.txt
    ├── allPeptides.txt
    ├── evidence.txt
    ├── libraryMatch.txt
    ├── matchedFeatures.txt
    ├── modificationSpecificPeptides.txt
    ├── ms3Scans.txt
    ├── msScans.txt
    ├── msms.txt
    ├── msmsScans.txt
    ├── mzRange.txt
    ├── parameters.txt
    ├── peptides.txt
    ├── proteinGroups.txt
    ├── summary.txt
    └── tables.pdf

```

## 2.1 Input single MaxQuant batch

You can choose one of the following options:

1. Select four txt <a href="#filenames">files</a>
2. Zip the batch (e.g. `study1.zip`) and submit this single file.


## 2.2 Input multiple MaxQuant batch

To observe multiple batches you can zip each batches separately and submit multiple zip files as input.

For example, `study1.zip` and `study2.zip`.


# 3. Prediction

This section describes file type/structure for input file in **Prediction** tab of the application

Refer to section [2](#2-qcmap).



# 4. Database

This section describes file type/structure for input file in **Database** tab of the application.

To generate a database, refer to instructions in section [2](#2-qcmap). Only zipped files can be uploaded.

**Note 1:** When generating the database, you are required to give names of all instruments in the batches you submit. It is important that all the instrument names matches to those given as sample names (case insensitive) as this is used to identify which instrument a sample was run from.


**Note 2:** Although there are no issues in generating the database file with single sample in the batch, in order to use this database for the application, minimum of 20 sample should be generated for each instrument for accurate assessment of the sample quality. This is because the prediction of the score will not be as accurate with small number of training data.
