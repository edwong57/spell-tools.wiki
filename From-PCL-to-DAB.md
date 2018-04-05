
From PCL to DAB

DAB files or Quantized DAB files can be produced from PCL files as follows.

    Distancer: Calculate gene-gene correlation.
    Dat2QDab: Convert .dat files to .qdab files. 

These steps are not part of the standard SPELL pipeline, but are supported by the pipeline script.
Distancer

Run Sleipnir Distancer on the final .pcl file.

Input: final .pcl file

Output: dat file

Important arguments:

    Maximum virtual memory size (default 8GB) 

Failures:

    If more than maximum virtual memory is used the program will crash. 

Dat2QDab

Run Sleipnir Dat2Dab on the .dat file to create a compressed (quantified) dab file.

Input: dat file

Output: qdab file

Important arguments:

    Maximum virtual memory size (default 8GB)
    Quant file that contains a single line: "-1.5\t-0.5\t0.5\t1.5\t2.5\t3.5\t4.5\n" 

Failures:

    If more than maximum virtual memory is used the program will crash. 

Updated 2011-06-14 