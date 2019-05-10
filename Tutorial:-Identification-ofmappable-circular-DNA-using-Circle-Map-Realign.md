This is a tutorial explaining step by step how to go from the raw data (the fastq files) to a interpretable, tab separated [BED file](https://genome.ucsc.edu/FAQ/FAQformat.html) indicating the chromosomal coordinates of DNA circles. To make the tutorial, we have simulated Illumina reads coming from a circular DNA from some unknown region of the human genome. The aim of this tutorial is to use **Circle-Map** in order to recapitulate the circular DNA origin.

### Requirements to run this tutorial

* GNU/Linux
* The Burrows Wheeler aligner ([BWA](https://github.com/lh3/bwa))
* ([SAMtools](https://github.com/samtools/samtools))
* ([Circle-Map](https://github.com/iprada/Circle-Map))


# Step 1: preparing and downloading the data

The first thing we need to do, is to download the human genome reference. In this tutorial we will use the hg38 version, which can be downloaded from UCSC using:

    wget http://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz


Now, decompress it using **gzip**:

    gunzip -d hg38.fa.gz

Finally we need create the index of the reference genome, which are a set of files required by the aligner to map the reads to genome. They can be created using the following command:
 
    bwa index hg38.fa




## First step: alignment of the raw

bwa mem -q /home/iprada/small_size_projects/canonical_hg38/hg38.fa unknown_circle_reads_1.fastq unknown_circle_reads_2.fastq > unknown_circle.sam

To qname-bam

samtools sort -n -o qname_unknown_circle.bam unknown_circle.sam
to sorted bam
samtools sort -o sort_unknown_circle.bam unknown_circle.sam

#extract reads 
Circle-Map ReadExtractor -i qname_unknown_circle.bam

# sort SV reads 
samtools sort -o sort_circle_qname_unknown_circle.bam circle_qname_unknown_circle.bam

Index
samtools index sort_circle_qname_unknown_circle.bam
samtools index sort_unknown_circle.bam

#realign 

Circle-Map Realign -i sort_circle_qname_unknown_circle.bam -qbam qname_unknown_circle.bam -sbam sort_unknown_circle.bam -fasta /home/iprada/small_size_projects/canonical_hg38/hg38.fa -o my_unknown_circle.bed


