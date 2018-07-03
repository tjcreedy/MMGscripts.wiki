# Description

In conjunction with running blast against a custom database comprising reference sequence or sequences, this script allows easy filtering of large files of sequences according to one or many references sequences.

MMGblastfilter takes one or more fastq files and filters sequences based on one or more blast output files. Generally if more than one file is passed they will be the forward and reverse reads of a single library, and the blast output files will be those produced by blasting each of these reads files separately. In such a case, this script removes the need to concatenate two blast files.

Filtering can either `-keep` or `-remove` sequences that are present in the blast files. These two flags cannot be used together. A separate fastq is output for each input fastq.
	
# Usage

`MMGblastfilter -fastq <in.fq> [-fastq <in2.fq>] -blast <in.txt> [-blast <in2.txt] [-suffix <text>] [-keep] [-remove]`

# Arguments

|Argument|Description|
|---|---|
|`-fastq`|The file path of a fastq to filter. Each fastq requires a separate --fastq argument.|
|`-blast`|The file path of a blast output, tab-delimited, in which the first column is query names - as output by blast format 6. Each blast output requires a separate `-fastq` argument.|
|`-suffix`|Optional. Text to add to the file name of the output fastqs.|
|`-keep`|Keep any sequences in fastq that are present in the blast files.|
|`-remove`|Remove any sequences in fastq that are present in the blast files.|
|`-help`|Prints out this helpful message.|
