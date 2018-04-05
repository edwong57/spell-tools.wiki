
fetch_GSE

The following is based on the output of "fetch_GSE --help" for version 0.2.2 of this script.

Syntax: fetch_GSE [OPTIONS]

This script can be used: 1) to obtain a list of GSE record identifiers for a specific organism; 2) to download a set of GSE record files for a specific organism.

Here a "GSE record identifier" is a string (such as GSE18) of the form GSEn where n is a GSE accession number, and a "GSE record file" is a file with filename of the form GSEn_family.soft.gz

To download GSE record files, the destination directory must be specified using the "--download" option.

If the -o option is not specified, GSE record identifiers are written to stdout.

Options:

  -o FILE              :: file into which the selected GSE record identifiers are to be written
  -h  | --help         :: this help
  -k  | --keep         :: keep temporary files
  -q  | --quiet        :: passed to wget
  -nv | --no-verbose   :: passed to wget
  -v  | --verbose      :: verbose mode
  --include FILE       :: file of GSE record ids to include, one per line (lines beginning with # are ignored)
  --exclude FILE       :: file of GSE record ids to exclude, one per line
  --download DIRECTORY :: the directory into which GSE record files are to be downloaded

Criteria:

  --by-array           :: equivalent to: --series-type "Expression profiling by array"
  --organism ORGANISM  :: taxonomic term (see below); default is Saccharomyces+cerevisiae
  --since ID           :: if ID is an integer, then ignore GSE records with GSE accession  
                          numbers less than or equal to ID; similarly if ID is a GSE record
                          identifier (see example below)
  --since YEAR/ | YEAR/MO :: ignore GSE records with a publication date earlier than the specified
                          year (or year and month); YEAR should be a four-digit year,
                          and MO should be a two-digit month (see example below).
  --series-type TYPE   :: retain only those GSE records of the specified series type (see below)
  --series-types FILE  :: retain only those GSE records with a series type equal to one of the
                          types in the file FILE (one TYPE per line)
  --minimum N          :: minimum number of samples (Series_sample_ids)

Notes:

    ORGANISM may in principle be any NCBI taxonomic term (http://www.ncbi.nlm.nih.gov/Taxonomy) but not all such terms have associated GSE data; if ORGANISM is specified with a leading or trailing "*" it will be interpreted as a wildcard character.
    Only one of --include and --exclude may be specified.
    If "--include FILE" is specified then "--download DIRECTORY" should also be specified.
    "--since GSEn" will be interpreted as "--since n"
    "--since 2005/01" includes January 2005.
    wget is run with the -N option to avoid unnecessary downloads. 

Specifying a series type is equivalent to the GEO query term "TYPE"[Dataset Type]. Illustrative valid values of TYPE are:

    Expression profiling by array
    Genome variation profiling by genome tiling array
    Expression profiling by genome tiling array
    Genome variation profiling by array 

Examples:

    To fetch GSE records with GSE ids greater than 1986: 

fetch_GSE --download . --since GSE1986

    The following are equivalent methods for fetching GSE ids published since the beginning of 2009: 

fetch_GSE --since 2009/01
fetch_GSE --since 2009/

References:

    http://www.ncbi.nlm.nih.gov/geo/info/qqtutorial.html (Querying GEO Datasets)
    http://www.ncbi.nlm.nih.gov/Taxonomy (Taxonomic terms admissible as ORGANISM) 

Version: fetch_GSE 0.2.2

See source for copyright and licensing details.
