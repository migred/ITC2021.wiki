# INTRODUCTION #


At the moment, Next Generation Sequencingg platforms (NGS) provide a large amount of information whose analysis and the conclusions obtained will depend on the source of the sequenced DNA molecule. Thus, we can use:

1. Genomic DNA from an isolated organism. We will be able to reconstruct the genomic sequence of the organism (**Assembly**) and with subsequent analysis predict the genes it carries (**Annotation**).

1. cDNA coming from RNA purification of an organism or set of organisms in a given situation. We will be able to determine the transcriptional pattern of that organism (**Transcriptomics**) and how it is modified in different environmental situations or different genetic backgrounds (mutants).

1. Fragments of genomic DNA that have been associated with a transcription factor or a protein of interest (**ChIP**). This analysis will make it possible to determine the regions to which the transcription factor is associated, thus delimiting the promoter regions that it regulates.

1. Genomic DNA from individuals of the same species. We will be able to study the presence of polymorphisms, either point polymorphisms (**SNPs**) or modifications due to insertions and/or deletions (**INDELs**).

1. PCR products of phylogenetic markers (16S) to determine the microbial composition of an environmental population (**Amplicon/targeted/Barcode Metagenomics**. The estimated diversity also allows us to predict the potential functions of these populations (functional metagenomics).

1. Genomic DNA of a complex environmental population. Advances in NGS platforms and computing power allow us to obtain partial assemblies of the genomes of the most abundant species, providing information not only on microbial composition but also on the different gene functions (**Shotgun metagenomics/Whole Metagenome**).

All data analysis can be carried out using free software but most of them only work on UNIX based operating system such as MacOS and Linux. However, in recent years Microsoft has modified Windows to include a Linux kernel subsystem in order to compete in the open source software community.

In this course we will focus on the study of protocols that allow the analysis of data from Targeted metagenomics studies. Since the programs run on Unix, we will start by learning a little bit of the basics of this OS. We will then discuss the NGS platforms and the processing of the output files.  We will continue with a brief introduction to Targeted metagenomics and finish by explaining the analysis protocol/pipeline using QIIME2 as reference as it is one of the suites most used as a reference, QIIME2. Thus, the syllabus for this course will be as follows.

1. Introduction to Linux
    1. Linux File System
    1. Linux Command Line
        1. How to navigate along File System Tree
        1. How to create files
        1. How to manipulate files
        1. Working with commands
        1. Pipelines
            1. Standard Input
            1. Standard Output
            1. Standard Error
     1. Programs repositories
        1. Apt
        1. Anaconda
            1. Installing QIIME2
     1. Bioinformatic software are exclusive for Linux?
        1. What about Windows Subsystem for Linux
1. Next Generation Sequencing
    1. Illumina amplicon sequencing
    1. Output files
        1. FastQ Format
        1. Quality Checking
        1. Trimming by quality
1. Brief introduction on targeted metagenomics
    1. Objectives
    1. Classifying sequences within a population
        1. OTUs
        1. ASVs
1. Introduction to QIIME2
    1. Core concepts
        1. Artifact data files
        1. Visualizations data files
        1. Methods and visualizers
    1. Workflow
        1. Demultiplexing
        1. Manifest file, Metadata File
        1. ASVs determination using DADA2 in R
        1. ASVs sequences alignment and phylogenetic tree build
        1. Taxonomic databases
            1. Sources
            1. Importing taxonomic databases into QIIME2
            1. Classifier construction
        1. Taxonomic assignation
        1. Diversity analyses
            1. Alpha diversity
            1. Beta diversity
            1. Determination of differentially enriched ASVs among samples using DESeq2 in R
        1.Plotting results in R
 

1. [Introduction to Linux](https://github.com/migred/ITC2021/wiki/Introduction-to-Linux)
1. [Introduction to R](https://github.com/migred/ITC2021/wiki/Introduction-to-R)
1. [[Cómo determinar las poblaciones de una muestra compleja usando marcadores filogenéticos>>doc:.QIIME2.WebHome]]
