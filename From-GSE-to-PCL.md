
From GSE to PCL

This page gives step-by-step instructions for generating PCL files from GEO series family.soft files, together with some examples.

For an overview of SPELL Data Processing, please visit the Home page. More detailed information about a particular script can be obtained by using its --help option.

GEO series family.soft files are referred to as GSE files since their filenames begin with "GSE". This prefix is also used for derived files.
File Naming Conventions

The spell-tools scripts adhere to a set of file naming conventions. In particular:

    If a GEO series file for GSEnnnn has two platforms, GPLpppp and GPLqqqq, then the result of splitting GSEnnnn_family.soft will be GSEnnnnGPLpppp_family.soft and GSEnnnnGPLqqqq_family.soft
    If a family.soft file, GSE{name}_family.soft, has N samples, and if M samples are excised, then the resulting file will, by default, be named GSE{name}_s{DIFF}_family.soft, where DIFF is N-M.
        For example, if GSE123GPL456_family.soft has 53 samples of which 10 are excised, the resulting file would be named GSE123GPL456_s43_family.soft 
    The final PCL files produced by the pipeline script have names ending with ".final.pcl". 

Step-by-step Instructions

First, if you have not already done so, download the spell-tools scripts. This can be done by cloning this repository (hg clone https://bitbucket.org/peak/spell-tools) or using the get source feature of bitbucket (see the "get source" pull-down menu near the top of this page). It will be assumed henceforth that the repository has been downloaded into a directory named spell-tools, and that the scripts are therefore in a directory named spell-tools/bin

(If you cloned the repository, then you can check for updates by running hg incoming; to update the local copy, run hg pull -u.)

Next, run fetch_GSE and/or select_GSE to obtain a directory of GSE files. Unless otherwise instructed, the spell-tools scripts assume that these are in the spell-tools/data/download directory.

The NCBI GSE files are normally downloaded as .gz (gzip) files. Feel free to run gunzip on all or some of them. The scripts can handle GSE files whether or not they have been compressed.

Once the GSE files have been selected, the split-gse-by-platform script should be run, to split multi-platform GSE files into single-platform files. This is important because of KNNImputer.

Given a set of GSE files, split-gse-by-platform will produce a directory of files suitable for processing through the SPELL pipeline. By default, split-gse-by-platform proceeds as follows:

    single-platform GSE files will be moved to the target directory;
    multi=platform GSE files will be split into single-platform files, each of which will either be placed in the target directory or removed if it does not contain sufficiently many samples (GSM); a multi-platform GSE file named GSEnnn_family.soft will be split into files with names of the form GSEnnnGPLmmm_family.soft, where "GPLmmm" is a GEO platform id. 

Once a set of GSE files has been assembled in a single directory, you may run the pipeline, but we suggest that before doing so, you review the pattern of GSM-overlaps using the script analyzeGSMs. Since the analysis of GSM overlaps should be done globally on all GSE files for the species in question, we recommend that the analysis be done as soon as possible.

The analysis performed by analyzeGSMs is geared towards excising redundant samples and possibly entire GSE files. The script can also be used to automate the entire process of creating a directory with suitable family.soft files for the main SPELL pipeline. Example 1 below illustrates this mode of operation.

Alternatively, as in Example 2 below, the recommendations produced by the script can be used to guide the use of split-pcl. That is, once the PCL files have been created, the script split-pcl may be used to review and optionally split them interactively. The script presents the user with a listing of column names, from which a selection can then be made.
Examples

In these examples, unless otherwise specified, it is assumed that we are only interested in Saccharomyces cerevisiae, the "KEGG ID" of which is "sce". If you wish to run the pipeline for a different species, the genome name must be specified explicitly.
Example 1: From soup to nuts

In this example, the excision of redundant samples is automated, so there is no need to run split-pcl.

First, cd into the directory in which the spell-tools repository is to be created. Then:

# Clone the spell-tools repository
hg clone https://bitbucket.org/peak/spell-tools
cd spell-tools

# Set SPELL_TOOLS to be the pwd.  For example, using "sh" or "bash":
SPELL_TOOLS=`pwd`

# Copy some GEO series files into data/download:
bin/fetch_GSE --since 2011/01 --minimum 6 --by-array --pubmed --download data/download
cd data/download
$SPELL_TOOLS/bin/split-gse-by-platform --out sce --winnow sce --hardlink --minimum 6 GSE*.soft.gz
cd sce

# Analyze the sample overlaps and execute the recommended operations.
# The "--link" option creates hard links instead of copying files from which no excisions need be made.
# This option can only be used if the output directory is on the same file system as the input files.
$SPELL_TOOLS/bin/analyzeGSMs --dir . --out resolved/gse-gsm.txt --proceed --link

# Now run the pipeline:
cd resolved
$SPELL_TOOLS/bin/pipeline --in . GSE*.soft

The pipeline script retains certain intermediate files. The only PCL files that are relevant for SPELL are those with names ending in final.pcl.
Variations

analyzeGSMs produces a file of directives for resolving sample overlaps. If you wish, this file (named excisions.txt) can be reviewed and modified before proceeding. Specifically, instead of running analyzeGSMs as shown above, you would:

    run analyzeGSMs without the "--proceed option"
    edit excisions.txt
    run excise-gse-by-sample with the --excisions option 

For example:

$SPELL_TOOLS/bin/analyzeGSMs --dir . --out resolved/gse-gsm.txt

$SPELL_TOOLS/bin/excise-gse-by-sample --out resolved --excisions excisions.txt --link

Next, you can run pipeline as before.
Example 2: Splitting the PCL files interactively

In this example, we proceed as above up to and including running split-gse-by-platform. We then conduct the GSM analysis using the "--dict" option so that we can see the sample titles, run the pipeline, and finally use split-pcl interactively.

# Proceed as in Example 1 up to and including //split-gse-by-platform//.
# To analyze the sample overlaps:
$SPELL_TOOLS/bin/analyzeGSMs --dir . --dict gsm.dict

# Now run the pipeline:
$SPELL_TOOLS/bin/pipeline -v --in . GSE*.soft

cd $SPELL_TOOLS/data/sce

# If only a handful of PCL files needs to be reviewed for splitting, 
# you can specify them on the command line using the syntax: 
# $SPELL_TOOLS/bin/split-pcl file ...

# Alternatively, if you wish to review every PCL file for possible splitting:
# $SPELL_TOOLS/bin/split-pcl GSE*final.pcl

# If REVIEW is a file containing a list of PCL files for review, one per line:
# $SPELL_TOOLS/bin/split-pcl $(cat REVIEW)

Reviewing the .pcl files for possible splitting would normally be done in conjunction with a web browser pointing to http://www.ncbi.nlm.nih.gov/gds

Please note that if PCL files are manually split, the process of assembling a set of PCL files for SPELL is currently also a manual one.
Resumption

It is possible that one step in the pipeline may fail for one or more files, requiring a manual fixup. In this case, the following procedure is recommended.

After the failure:

    Run the pipeline again for the GSE file (or files) but with the --keep option (to keep intermediate files)
    Create (or recreate) the files that were not correctly created.
    Run the pipeline for the files, but with the --resume option. 

If the --keep option had already been used, the first step above need not be repeated. You may wish to use the --skip option as well, but it should be used with care.

Here is an example with #comments, assuming that the pipeline failed for GSE1986:

# Run with --keep to ensure any intermediate files are kept:
cd spell-tools
bin/pipeline --keep GSE1986

# Now correct the problem.

# Finally, resume the pipeline:
bin/pipeline --resume GSE1986

Troubleshooting

One likely point of failure is the initial step in the pipeline: SeriesFamilyParser.java uses heuristics to determine the relevant rows and columns of the GSE soft files. If these heuristics fail, then:

    run the interactive script seriesFamilyParser.rb to create the PCL file; and then
    run createInfoFile to create the .info file from the .soft and .pcl files. 

Another issue might be the gene names fail to map in the final.pcl file. In this case, check the sce.map file. The columns may need to be reversed -- spot # should be in column 1 and gene name should be in column 2
This awk command can be used: awk '{ t=$1; $1=$2; $2=t; print }' filename > output_filename
> awk '{ t=$1; $1=$2; $2=t; print }' sce.map > sce-swap.map
Then, replace the original sce.map file with the new one: 
> mv sce.map > sce-original.map
> mv sce-swap.map > sce.map

Then rerun the scripts.

Other points of possible failure involve memory allocation issues. Some scripts allow the java "-Xmx" flag to be set.
See also

    excisions.txt

Updated 2011-09-13 