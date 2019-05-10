This is a tutorial explaining step by step how to go from the raw data (the fastq files) to a interpretable, tab separated [BED file](https://genome.ucsc.edu/FAQ/FAQformat.html) indicating the chromosomal coordinates of DNA circles. To make the tutorial, we have simulated Illumina reads coming from a circular DNA from some unknown region of the genome. The aim of this tutorial is to use **Circle-Map** in order to recapitulate the circular DNA origin.

### Requirements to run this tutorial

* GNU/Linux
* The Burrows Wheeler aligner ([BWA](https://github.com/lh3/bwa))
* ([SAMtools](https://github.com/samtools/samtools))




use a minimal example of of reads simulated from a circular DNA formed from the human genome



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


