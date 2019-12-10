UNDER DEVELOPMENT

This is a step-by-step tutorial explaining how to go from the raw sequencing data (fastq files) to a interpretable file containing the chromosomal coordinates of the repetitive DNA circles present in your sample. In order to create friendly tutorial we have simulated reads from a tandem duplication present in the _Saccharomyces cerevisiae_ genome.The aim of this tutorial is to use *Circle-Map Repeats* to detect the DNA circle formed from the tandem duplication.

## Requirements to run this tutorial

* GNU/Linux
* The Burrows Wheeler aligner ([BWA](https://github.com/lh3/bwa))
* [SAMtools](https://github.com/samtools/samtools)
* [https://github.com/iprada/Circle-Map](Circle-Map)

# Step 1: preparing and downloading the data

## Downloading the raw data

We can download the left and right Illumina reads using the following commands

    wget https://raw.githubusercontent.com/iprada/Circle-Map/master/tutorial/repetitive_region1.fastq
    wget https://raw.githubusercontent.com/iprada/Circle-Map/master/tutorial/repetitive_region2.fastq