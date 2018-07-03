
# Introduction
This wiki provides the documentation for the MMGscripts set of perl scripts. You might want to follow one of these links, or continue reading for some general information

[[MMGblast|MMGblast]]

[[MMGblastfilter|MMGblastfilter]]

[[MMGmasterbaiter|MMGmasterbaiter]]

[[Something not working?|Something's not working!]]

### Skip to:

[Background](#background)

[Accessing the MMGscripts](#accessing-the-scripts-on-the-nhm-servers)

[Which script should I use?](#pipelines)

# Background

The MMGscripts are a set of perl scripts to speed up some of the simple bioinformatics procedures that form part of an Mitochondrial MetaGenomics pipeline.

In particular, two scripts work to make blast filtering easier: MMGblast allows blasting multiple reads files in one command, and MMGblastfilter uses these blast results to easily filter reads files. 

MMGmasterbaiter is a much more complicated script that is still under construction. Its purpose is to easily match unidentified mitochondrial contigs with barcodes for the purposes of identification. 

# Accessing the scripts on the NHM servers

The three MMG scripts can be found in the directory /dd/vls/MMGscripts (Volger Lab Scripts) on all three of the NHM servers. This is a repository of the scripts I have written for the lab. Currently only I have write permissions in this folder but if you have a script you want to add let me know. The default way of accessing a custom script like this would be to type on the commandline:

`$ perl /dd/vls/MMGscripts/MMGblast <opts> <files>...`

However, if you want to save some time and typing, the three MMG* scripts have been set to executable. You can add the /dd/vls/MMGscripts/ directory to your linux PATH, which is a list of directories that linux searches for the program you give on the command line. To do this, carry out the following two commands

`$ cd /dd/vls/MMGscripts`

`$ ./AddWDtoPATH`

`$ source ~/.bashrc`

This runs a simple bash script that adds the directory you are currently in to your PATH variable. It should work straight away, you can test this by returning to your home directory and running one of the scripts:

`$ cd ~`

`$ MMGblast`

If this gives you an error about not having any files, then it’s worked and you’re successfully calling the script. If it gives you a “command not found” error, try restarting your session

# Pipelines

A standard MMG pipeline goes as follows:

1. Run quality control on reads files
2. Run quality filtering and/or adapter trimming on reads files
3. BLAST reads against a set of references to find putative mitochondrial reads (Use MMGblast here!)
4. Use the results from 3. to extract only putative mitochondrial reads (Use MMGblastfilter here!)
5. Undertake assembly with different assemblers
6. Undertake a super-assembly with all output contigs
7. Clean up and edit final contig set
8. Match final contigs against a set of barcodes (Use MMGmasterbaiter here!)