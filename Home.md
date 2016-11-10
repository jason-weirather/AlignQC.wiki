AlignQC is a pure-python solution designed to analyze BAM format alignment data and report useful information about the composition and quality of the data including: Mappability, Error rates, Error Patterns, Transcriptome Coverage, Full/Partial-length Detection of Isoforms, Rarefraction Cruves, 5' to 3' bias.  AlignQC is free to use and modify under the Apache 2.0 license.

The python libraries used in AlignQC are also free to use and develop tools under the Apache 2.0 license and are available from [Au-public](https://github.com/jason-weirather/Au-public/tree/master/iron/pythonlib/Bio).

## What does AlignQC do?

The purpose of AlignQC is to 
1. Give a bioinformatician as much information as possible about a long read transcriptome alignment.
2. Make that information **EASY** to share with other collaborators who may not be as techincally savvy.  
3. Give users a compressed all-in-one archive of the analysis with both CLI and browser access to all of the data generated in the analysis for future use.

The way we do this was inspired by the ever-useful [FastQC](www.bioinformatics.babraham.ac.uk/projects/fastqc) software: Providing users with an html output that has all the images and data URI encoded into the document.

This way we can provide collaborators with either 
* A "_portable_" xhtml file with just the viewable images and primary statistics in a single file.
* A "_full_" xhtml file with ALL data and high resolution figures in a single file.

And the bioinformatician can continue to make use of
* A folder with all the analysis data
* The xhtml file with CLI access to any of the analysis data

The full xhtml may seem ideal, but as data sizes grow, this file type may be difficult for browsers to render, and slow for standard xml parsers to extract data.

# Quickstart

## Inputs

**AlignQC requires a BAM format alignment file.**

The file does not need to be ordered.  AlignQC aim's to be fully supportive of features in the [SAM specification](https://samtools.github.io/hts-specs/SAMv1.pdf) from [Samtools](http://samtools.sourceforge.net/).  At present, AlignQC does not parse multiple alignment paths per alignment line (e.g. secondary alignments embedded at the end of the line will not be parsed).  Alignment lines are considered part of the same read if they have the same query name, and if a primary alignment is not specified for each query name in the flag, AlignQC will choose a best alignment from the alignment line that has the longest mapped length.

Including quality scores and query sequence in the BAM is not necessary for basic mappability statistics, and annotations, but a query sequence is required for error pattern analysis.

Run time is also directly related to the size of the BAM file.  If you are running a single PacBio SMRT cell, or ONT flow cell, run time is fine.  However, once you exceed 1M reads, the run time and memory requirements grow large.  Optimizing is the highest priority for AlignQC right now to keep AlignQC relevant as throughput on sequences will continue to grow.

### Input options

**A reference genome fasta file** 
is necessary for error pattern analysis.  The BAM file will also need the query sequences to be included.

## Outputs

## 