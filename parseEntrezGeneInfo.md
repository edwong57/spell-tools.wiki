
parseEntrezGeneInfo

This page documents two scripts used in the SPELL Data Processing pipeline. Together, they generate the "gene map file" required in the mapGeneNames step.
Wrapper

Source code: parseEntrezGeneInfo

parseEntrezGeneInfo is a wrapper for the Python script described below. The wrapper handles the downloading or refreshing of NCBI data, and has defaults suitable for the SPELL pipeline for yeast. For yeast, it can be run without any arguments.
The Python Script

Source code: parseEntrezGeneInfo.py

The Python script is from troilkatt/scripts/parseEntrezGeneInfo.py

parseEntrezGeneInfo.py parses the Enztrez gene_info file for an organism to create the gene mappings using the following rules:

    The taxonomy ID for the row should match the taxonomy ID for the organism
    The type of gene is "protein-coding".
    For rows with duplicate gene ID, the gene ID of the latter is changed to the gene ID of the first
    Add all synonyms that map to a single gene ID.
    Add all database synonyms that map to a single gene ID.
    Add the symbol systematic name to gene ID mapping.
    Add the systematic name to gene ID mapping.
    Add the identity gene ID to gene ID mapping.
    Add additional synonym to gene ID mappings read from additional files, but filter out all that do not map to a valid gene ID. 

