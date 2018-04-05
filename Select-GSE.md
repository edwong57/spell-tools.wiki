
select_GSE

The following is based on the output of "select_GSE --help" for version 0.0.9 of this script.

Syntax: select_GSE [OPTIONS] file ...

Given a set of GSE "soft" files, this script can be used:

    to select those which satisfy certain constraints;
    to remove, move, or gzip those that do not satisfy the constraints. 

Unless one of the actions (--remove, --move, or --gzip) is specified, the filenames of those files which satisfy the constraints are written to the file specified by the -o option or to stdout.

In this documentation, the term "GSE soft file" refers to a (possibly gzipped) GEO "series record" file. Normally such files have names of the form GSEn_family.soft (or GSEn_family.soft.gz if compressed), where n is the GSE accession number, but this script allows any file names to be used on the command line, or in the inclusion or exclusion lists specified respectively using the --include or exclude options.

The term "GSE record identifier" refers to a string (such as GSE18) of the form GSEn where n is a GSE accession number. If the file names used on the command line (or in the include file) are given in standard form, then then the exclusion list may consist of GSE record identifiers.
Options
General options

In the following, "FILE" may be a file, an input stream, or - for stdin.

  -h  | --help         :: this help
  -v  | --verbose      :: verbose mode; in this mode, informational
                          messages are written to stdout.
  -o OUTFILE           :: file into which the selected file names are to be written
  --include FILE       :: file of GSE record ids to include, one per line
                          (lines beginning with # are ignored)
  --exclude FILE       :: exclude files with GSE record ids specified in
                          FILE (one per line). Besides comments (lines
                          beginning with #), the file should consist entirely
                          of filenames, of GSE record identifiers
                          (GSEnnn), or of integers (nnn).  In the last
                          two cases, files named GSEnnn_family.soft
                          and GSEnnn_family.soft.gz will be excluded
                          where nnn is the specified integer.

Options specifying selection criteria

  --organism ORGANISM  :: taxonomic term (see below); default is 
  --public YYYY MM DD  :: select files with a "public" date on or after the specified date
  --since YEAR | YEAR/ | YEAR/MO :: ignore GSE records with a "Series_status" 
                          date earlier than the specified year (or
                          year and month); YEAR should be a four-digit
                          year, and MO should be a two-digit month
                          (see example below).
  --minimum N          :: minimum number of samples (^SAMPLE)
  --by-array           :: equivalent to: --series-type "Expression profiling by array"
  --series-type TYPE   :: retain only those GSE records of the specified series type (see below)
  --series-types FILE  :: retain only those GSE records with a series type equal to one of the
                          types in the file FILE (one TYPE per line)

Options specifying actions

  --gzip               :: gzip the files that do NOT satisfy the constraints
  --move DIR           :: move the files that do NOT satisfy the constraints into DIR
  --remove             :: remove the files that do NOT satisfy the constraints

Notes

    ORGANISM must either be specified exactly as it appears in the Platform_organism field of the GSE soft file, or as a regular expression. In the latter case, selection will be made based on a match with the value specified in that field. See http://www.ncbi.nlm.nih.gov/Taxonomy
    If --include is specified then files specified on the command line will be ignored.
    Both --include and --exclude may be specified. 

Series Types

Specifying a series type is equivalent to the GEO query term "TYPE"[Dataset Type]. Illustrative valid values of TYPE are:

    Expression profiling by array
    Genome variation profiling by genome tiling array
    Expression profiling by genome tiling array
    Genome variation profiling by array 

Performance considerations

    Selection proceeds from left to right in the order in which the selection criteria are specified.
    zgrep is used for gzipped file, so it may be better to gunzip them first. 

Examples

The following two examples are equivalent. Each selects from the specified files those that were published on or after Jan 1, 2009, having at least 6 arrays, and that are not identified in the file expression.GSEids:

    select_GSE --since 2009 --minimum 6 --exclude expression.GSEids *.soft
    select_GSE --public 2009 01 1 --minimum 6 --exclude expression.GSEids *.soft 

See also

    fetch_GSE 

References

    http://www.ncbi.nlm.nih.gov/geo/info/qqtutorial.html (Querying GEO Datasets)
    http://www.ncbi.nlm.nih.gov/Taxonomy (Taxonomic terms admissible as ORGANISM) 

Version: select_GSE 0.0.9

See source for copyright and licensing details.

Updated 2011-07-15 