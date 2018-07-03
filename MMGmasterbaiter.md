# Description

This script carries out baiting of anonymous contigs using known barcodes to identify contigs. Most simply, the script requires two files: a fasta of contigs and a fasta of barcodes. In the latter file, the taxonomic name of each barcode is by default taken to be the first part of each fasta header separated by one of "_", "-" and/or ".". Thus the taxonomic name of the sequence with header ">col324_sample4.extract1-5" will be taken to be "col324". The part number can be specified using the -namefield option.

Optionally, two further files may be passed: a taxonomy file and a libraries file. Each of these should be a tab- or comma-separated tabular file, with no header row. The first column of the taxonomy file should contain taxonomic names in the same format as the barcode headers, with subsequent columns containing taxonomic ranks, in descending order. These may be in separate columns or in a single column separated by ";". The first column of the libraries file should also contain taxonomic names in the same format as the barcode headers; in this case, the third column should contain a number indicating the MMG library in which this species is expected to be found.
	
The first function the script undertakes is to parse the barcodes for duplicates. This is an important quality filter before baiting to better ensure that contigs are matched to the correct taxonomic name. If duplicates are found, the script will BLAST the sequence against a local genbank data and generate a best-guess taxonomy for the match based on retrieved ncbi data for the hits. If a taxonomy file is passed to the script, it can automatically attempt to select the correct taxonomic identity for the duplicate based on taxonomies; if not, or if the -interactive flag is set, the user is presented with each duplicate and the list of options to select from. This process can take some time, so the script has the facility to save its current progress in identifying duplicates and be resumed later. If this option is selected, a file is saved to the current directory and an appropriate message is printed for the user; to resume, the same command should be run again with the addition of the -saved option specifying the path to the resume file. At the end of the first function, the unique barcodes are saved to a file.

The second function the script undertakes is to carry out baiting, which is performed with a simple BLAST of the contigs file against the barcodes file. These results are then parsed and a taxonomic name applied to contigs where possible according to the following logic:
* If only one hit is made, the taxonomic name of this hit is assigned to the contig
* Across multiple hits, the mean of the identities for hits from sequences with the same taxonomic name is computed
* The taxonomic name with the highest mean identity is assigned to the contig

If there are no hits for a contig or multiple taxonomic names tie for highest identity no hit is assigned. Multiple log files are output to a folder specified by the -output option. A table of the automatic taxonomic assignments of contigs is output, along with a fasta file containing the contigs with successful taxonomic assignments and with the assignments as sequence headers. The raw baiting BLAST results are output in order to manually validate, select or improve taxonomic assignments.

# Usage

## Basic use
	
`MMGmasterbaiter -contigs contigs.fa -baits baits.fa -interactive`

## With taxonomy file

`MMGmasterbaiter -contigs contigs.fa -baits baits.fa -taxonomy taxonomy.csv [-libraries libraries.csv -interactive]`

## Resuming a saved process

`MMGmasterbaiter -contigs contigs.fa -baits baits.fa -taxonomy taxonomy.csv [-libraries libraries.csv -interactive] -saved baits.savedprogress.log`

## All options
	
`MMGmasterbaiter -contigs contigs.fa -baits baits.fa [-taxonomy taxonomy.csv -libraries libraries.csv] [-interactive] [-saved baits.savedprogress.log] [-outpath dir/] [-verbose] [-namefield] [-threads] [-minid_duplicates n -minlen_duplicates n] [-minid_baiting n -minlen_baiting n] [-prop_taxmatch n]`

# Arguments

|Argument|Description|
|---|---|
|`-contigs`|Required. Path to contigs fasta file.|
|`-baits`|Required. Path to baits fasta file.|
|`-interactive`|Required if no taxonomy file. Flag to use interactive selection mode for duplicate resolution. Automatically sets verbose.|
|`-dupcheck|Optional. Flag to carry out duplicate checking|
|`-taxonomy`|Optional. Path to taxonomy tabular file|
|`-libraries`|Optional. Path to libraries tabular file|
|`-saved`|Optional. Path to resume saved duplicate resolution session|
|`-output`|Path to directory in which to save outputs. Default: current directory.|
|`-namefield`|Field number of bait headers (separated by "-", "." and/or "_"to use as taxonomic name. Default: 1.|
|`-threads`|Number of threads to use to use for BLAST. Default: 8.|
|`-minid_duplicates`|Minimum identity parameter passed to BLAST for blasting bait duplicates. Default: 100.|
|`-minlen_duplicates`|Minimum length parameter passed to BLAST for blasting bait duplicates. Default: 100.|
|`-minid_baiting`|Minimum identity parameter passed to BLAST for blasting contigs to baits. Default: 99.|
|`-minlen_baiting`|Minimum length parameter passed to BLAST for blasting contigs to baits. Default: 100.|
|`-prop_taxmatch`|Sensitivity parameter for BLAST best-guess taxonomy, 0-1. Default: 0.25. Increase for more conservative guesses.|
|`-verbose`|Prints useful messages along the way|
|`-help`|Prints out this helpful message.|