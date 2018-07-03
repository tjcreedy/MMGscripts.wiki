# Description

This script runs blast on each of a list of fastas against a supplied database. The outputs are saved in a directory specified. The blast command run is:
	
`blastn -db <database> -query <file> -out <out/file.blast> -task dc-megablast -evalue 1e-5 -max_target_seqs 1 -outfmt 6 -dust no -num_threads <threads>`
	
You can specify the number of threads to run each blast command on (-blastthreads) and the number of blasts to run simultaneously (-simulblasts). The total number of consecutive threads will be the product of these two values.

# Usage

`MMGblast -database <file> -simulblasts <n> -blastthreads <n> -output <path> <fasta1> [<fasta2>]`

# Arguments

|Argument|Description|
|---|---|
|`-database`|The path to blast database to search against, specified exactly as would be specified in a blast|
|`-simulblasts`|The number of simultaneous blasts to run.|
|`-blastthreads`|The number of threads to run each blast.|
|`-output`|Path to a directory in which to place the blast output files.|
|`-verbose`|Print useful info to the terminal.|
|`-help`|Prints out this helpful message.|