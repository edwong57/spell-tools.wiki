This description of the SPELL Data Processing Pipeline is a work in progress. It is incomplete and may be inaccurate.

For an overview of SPELL Data Processing, please see SPELL Data Processing.
SPELL Data Processing Pipeline

This page describes the individual steps within the SPELL data processing pipeline used to convert data from GEO into the PCL format.

Some notes on converting PCL files into DAB files using the Sleipnir tools Distancer and Dat2Dab are also provided here.

For information about the SOFT, PCL and INFO file formats, see File Formats.
Overview
Preliminary Steps

See Preliminary Steps
Pipeline Stages

The stages in the SPELL pipeline are as follows:

    convertSoft2Pcl or seriesFamilyParser or cel2pcl: convert respectively a GEO GSD dataset, GEO GSE series, or GEO supplementary CEL files to the PCL format.
    MissingValues: Set some low-quality values as missing and filter out genes and datasets with too many missing values.
    runKnnImpute: Fill in missing values with their most likely values.
    mapGeneNames: Map all gene names to the Entrez Gene ID.
    MeanGenesThatAgree; Average together duplicate genes.
    collectFinalData: Final numeric cleanup and consolidation. 

convertSoft2Pcl

Source code: convertSoft2Pcl.rb

Derived from: troilkatt/scripts/array_utils/spell/convertSoft2Pcl.rb

Input: GEO GSD dataset .soft file.

Output: .pcl file and .info file.

Expected failures: none

The .soft file is parsed to find the dataset table with the expression values to be written to the .pcl file, and to find meta-data tags written to the .info file. In addition some additional meta-data information is calculated for the expression values and written to the .info file. (used in insertMissingValues).

The dataset table format in a GSD soft file is well defined such that the PCL data table headers and expression values are found by parsing this format (refer to the source code for details). The EWEIGHT and GWEIGHT values are always set to 1.

The .info file is created by parsing the well defined GSD meta-data values, and by doing calculations for the missing values (see INFO for details).

See also: seriesFamilyParser and cel2pcl.
seriesFamilyParser

Source code: SeriesFamilyParser.java

Troilkatt source code: troilkatt/src/edu/princeton/function/troilkatt/tools/SeriesFamilyParser.java

Input: GEO GSE series .soft file.

Output: .pcl file and .info file.

Expected failures: non-microarray data will often fail since the gene name and/or expression value columns cannot be found. There is no solution for this fail since these files typically do not contains expression values.

The SeriesFamilyParser creates a .pcl and .info file similar to the convertSoft2Pcl script. However, the GSE series .soft file format is not well structured so it is necessary to guess which columns in each sample table contains the platform probe ID, gene names/IDs, sample probe ID's, and the expression values. The guessing is done by searching for keywords in the table headers. For the platform probe ID, sample probe ID, and, expression values the keywords are respectively: "ID", "ID_REF" and "VALUE". For the gene names the keywords are: "GENE_SYMBOL", "GENE SYMBOL", "GENE_NAME", "GENE NAME", "GENE ID", "ORF", "DDB". This list may need to be expanded when parsing a new organism since the keyword may be organism specific.

The info file calculation is the same as for GSD files.
cel2pcl

Source code: cel2pcl.py

Derived from: troilkatt/scripts/cel2pcl.py

Input: GEO series supplementary data in a tar archive.

Output: .pcl file.

Important arguments:

    Maximum virtual memory size: for big datasets the R script run as part of the conversion may use a lot of memory and may crash the machine or take forever to run.
    BrainArray CDF files are required for the specific platform used to create these files. 

Expected failures:

    If the R calculation uses more than the specified maximum virtual memory size (8-24GB) the conversion will fail. memory size can be increased.
    If there is no CDF file from BrainArray for the specific platform the program will exit. 

The cel2pcl scripts first unpacks the archive, uncompresses all CEL files, runs the troilkatt/scripts/R/ProcessCEL.R R script, adds gene name and gweight rows, and the eweight column to the PCL file, and finally creates the info file.

The R script does the necessary normalization in order to create the PCL file. The info file is created by running the RawPclParser (troilkatt/src/edu/princeton/function/troilkatt/tools/RawPclParser.java) to calculate the statistics for the expression values, and then merging the calculated information with meta-data extracted from the series .soft file.
MissingValues

Source code: MissingValues.java

Troilkatt source code: troilkatt/src/edu/princeton/function/troilkatt/tools/MissingValues.java

Input: .pcl and .info file

Output: converted .pcl file

Important arguments:

    Zeros as missing values from info file.
    Missing value cut-off value form info file. Expression values less than the cut-off are set as missing.
    Gene discard ratio: genes with more than 50% missing values are discarded.
    Dataset discard ratio: datasets with more than 50% missing values are discarded. The total values count does not include values in discarded genes.
    Minimum samples: datasets with fewer than 3 samples are discarded. 

This program sets a value in the output PCL file if:

    The zeros as missing values field in the info file is true and the expression value is zero.
    If the missing value cut-off is a valid number and the expression value is below the cut-off value.
    If the expression value is not a valid floating point number. 

The program prune bad data by:

    Discarding all genes with more than 100% missing values.
    Discard all datasets with more than 50% missing values in the included genes. 

runKnnImpute

Source code: runKnnImpute.rb

Derived from: troilkatt/scripts/array_utils/spell/runKnnImpute.rb

Input: .pcl file and .info file

Output: imputed .pcl file

The Ruby script is a wrapper for the Sleipnir KNNImputer program.

If the log transform field in the info file is false the expression values in the input file are log transformed (Math.log(val)). Then the Sleipnir KNNImputer program is run on either the input file or the log transformed input file. Finally, if the log transform field in the info file is false the imputed values are exponentiated (Math.exp(val)).

For the Ruby script, the arguments are:

  0 - pcl file to impute - pathname or filename
  1 - info file (aka configuration file - often GSEnnn.info or allInfo.txt)
  2 - path to KNN impute program
  3 - output filename

Important arguments for KNNImputer:

    Number of channels from info file.
    Log transform from info file.
    Maximum virtual memory size (default 8GB): for big datasets the KNNImpute program may use a lot of memory and may crash the machine or take forever to run.
    KNNImputer arguments: -k 10 -m 0.7 -d euclidean 

Failures:

    If KNNimputer uses more than available (8-24GB) it will crash. 

mapGeneNames

Source code: mapGeneNames.rb

Input: imputed .pcl file, info file, and gene mapping file

Output: mapped .pcl file

New: mapGeneNames.rb now allows the map file to be specified directly, e.g.

mapGeneNames.rb $GSE.pcl $GSE.info map=sce.map $GSE.mapped.pcl

See mapGeneNames for details.
MeanGenesThatAgree

Source code: MeanGenesThatAgree.java

Derived from: troilkatt/src/edu/princeton/function/troilkatt/tools/MeanGenesThatAgree.java

Input: mapped .pcl file

Output: averaged .pcl file

Average together duplicate genes. Pseudo code is as follows

  # geneSets is a set of genes in a pcl file with the same gene ID/Name

  for gene in geneSets.keys:
    if geneSets[gene].len == 1: # Only one row with this gene name in file
      write(gene, geneSets[gene].expressionValues)
    else:
      # Count number of genes that agree
      geneRows = geneSets[gene]
      for i in range(0, geneRows.size):            # for each gene pair
        for j in range(i + 1; geneRows .size):
          if geneRows [i] agree with geneRows [j]: # count number of genes that "agree"
            numAgree[i]++
            numAgree[j]++

      # Include a gene if it agrees with at least half of the others in the set
      for i in range(0, geneRows .size):
        if numAgree[i] >= ((numAgree.size - 1) / 2.0):
          numGood++
          update mean expression values with geneRows[i] values

      # If at least half of the genes are included, use the mean
      if (numGood > (numAgree.size / 2.0)):
        write(gene, meanExpressionValues)
      # else: discard the gene

To determine if two genes g1 and g2 agree the following formula is used:

  if normalizedDistance(g1, g2) > fCutoff: true

where fCutoff is

  bgMean + 0.5 * (mapMean - bgMean)

where bgMean is then mean calculated for an array distances created by:

  for i in range(0, rows.length):
    for j in range(0, rows.length):
      if randomValue() < 0.02 and rows[i].name != rows[j].name:
        distances.add( normalizedDistance(rows[i].expressionValues, rows[j].expressionValues)

and mapMean is the mean for the array distances created by:

  for set in geneSets where set.size > 1:
    for i in range(0, set.size):
      for j in range(i + 1, set.size):
        distances.add( normalizedDistance(set[i].expressionValues, set[j].expressionValues)

collectFinalData

Source code: collectFinalData.rb

Derived from: troilkatt/scripts/array_utils/spell/collectFinalData.rb

Input: averaged .pcl file and .info file

Output: final .pcl file

Arguments of collectFinalData.rb:

    the filepath of the pcl file
    the filepath of the .info file
    directory containing DivLogNorm.jar
    output directory 

Values for the following variables are taken from the .info file:

    Organism from the info file.
    Is log transformed from the info file. 

In addition, the DivLogNorm arguments are statically set to 0 1 0* (do not divide by individual medians, log transform if needed, do not normalize).

If the log transformed field in the info file is false, the DivLogNorm program is run with the "0 1 0" arguments which will:

    Not divide all genes by individual medians.
    Log transform all expression values.
    Not normalize all genes. 

The log transform is implemented as follows:

  if (val < 0)
    val = -Math.log(-val) / Math.log(2);
  else if (val > 0)
    val = Math.log(val) / Math.log(2);
  else 
    val = Math.log(0.001) / Math.log(2);

Note: The ruby script conditionally executes DivLogNorm.jar, the source for which is DivLogNorm.java (which in turn is derived from /troilkatt/scripts/array_utils/spell/DivLogNorm.java).

Updated 2011-06-30 