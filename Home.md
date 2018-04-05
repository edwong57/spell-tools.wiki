Welcome to the spell-tools wiki! 

This description of SPELL Data Processing is a work in progress. It is incomplete and may be inaccurate.
SPELL Data Processing

SPELL is a query-driven search engine for large gene expression microarray compendia. Several types of data are required to setup an instance of SPELL. This website describes the tools that have been developed to assist in that process.

Foremost amongst these is a script named pipeline for converting data from GEO into the PCL format. This script also supports the conversion of PCL files into DAB files using the Sleipnir tools Distancer and Dat2Dab, as described in further detail [here](https://bitbucket.org/peak/spell-tools/wiki/From%20PCL%20to%20DAB).

Additional scripts are provided for splitting up GSE and PCL files.

Some scripts (e.g. split-gse-by-platform and pipeline) are suitable for batch processing; others (e.g. split-pcl) are intended for interactive use.

All the SPELL Data Processing scripts accept the option -h or equivalently --h for help.
Overview
Prerequisites

A standard Linux or Mac OS X environment is assumed with:

    java/javac
    ruby (1.8 or 1.9)
    python 

In addition, the following program from the [Sleipnir](https://bitbucket.org/libsleipnir/sleipnir) library is required:

    KNNImputer 

Mercurial (hg) is also recommended in order to "clone" the spell-tools repository and keep the copy uptodate.
Preliminary Steps

The first step is to obtain a collection of GEO files. For GSE series data, this can be done with the help of two scripts, fetch_GSE and select_GSE. These support filtering by criteria such as organism type, series type, publication date, and number of samples (GSM identifiers):

    fetch_GSE retrieves selected files from the GEO repository;
    select_GSE makes a selection of files that have already been retrieved. 

Typically, therefore, fetch_GSE will be used to make a primary selection, and select_GSE will be used to select a subset of these. Both scripts have a wide range of options. In particular, select_GSE also has options to remove, move, or gzip those files that have not been selected.

GSE files with more than one relevant value of "Sample_platform_id" value should be split. The script split-gse-by-platform can do this in an automated way; it can also be used to winnow the samples based on an NCBI taxid, and to exclude resultant "family.soft" files with fewer than a specified number of samples.

Unwanted overlaps between the GSE series data may be eliminated by splitting the "family.soft" files or after the pipeline script has been run. In either case, the process is not currently fully automated, but the scripts analyzeGSMs and/or analyzeGSMs.rb can be used to provide a guide.
"gene map" file

The SPELL pipeline requires a "gene map" file (that is, a file with gene name mappings) for the organism of interest. This file is typically created using an NCBI "gene_info" file. The pipeline script will create the "gene map" file if it cannot be found, and so this preliminary step may be skipped. If however you wish to create the "map file" first, see parseEntrezGeneInfo for scripts supporting this step.
The SPELL Pipeline

Given a directory of GSE "family soft" files, the script named pipeline will generate the PCL files for SPELL. The script is self-documenting: type pipeline --help for details.

To run the pipeline script, it is normally not necessary to know about the details of the steps within the pipeline, but details about the process are available at SPELL Data Processing Pipeline.
Step-by-Step Instructions for Converting GSE Files to PCL Files

Step-by-step instructions for converting GSE files to PCL files are given on the page From GSE to PCL, which also includes specific examples and trouble-shooting guidelines.
See also

Pages referenced above:

    From GSE to PCL
    From PCL to DAB 

Other pages:

    File Formats -- details about the SOFT, PCL and INFO file formats.
    Administration
    Implementation Notes 

Wiki features

For a brief overview of this wiki's features and syntax, see Wiki Features.

Updated 2011-08-01 
