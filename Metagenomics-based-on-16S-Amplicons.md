# Introduction # 

To carry out this analysis we are going to use QIIME2 environment ([https://qiime2.org](https://qiime2.org) that integrates multiple tools to carry out the analysis of the sequences. Unlike what happened in previous versions, in this environment there are two kinds of files and plugins are used to analyze them:

## Artifacts

Data produced or handled by QIIME 2 is stored as QIIME 2 artifacts. A QIIME 2 artifact contains data and metadata. Metadata describe peculiarities of the data, such as type, format and how they were generated (source). An artifact in QIIME 2 normally presents the extension.qza.

Since QIIME 2 works with artifacts rather than data files (e.g. FASTA files), these artifacts must be created by importing tools. This process can be performed at any time during the proccess of analysis, although it is usually done at the beginning of the pipeline.  In addition, QIIME 2 features tools for exporting data from an artifact. See the [import guide](https://docs.qiime2.org/2020.11/tutorials/importing/) in the QIIME 2 page for more details.

## Visualizations

Visualizations is the other type of data generated in QIIME 2. These files are stored with the extension.qzv. As with artifacts, they also contain metadata. In addition, these files can be stored and shared so that collaborators can visualize the results.
Unlike artifacts, visualizations are the definitive output files of an analysis and can represent, among others, a table of statistical results, an interactive visualization, static images, or a combination of all of them. As they are definitive results they cannot be used as input for other analyses in QIIME 2.

---
**Trick/Recommendation**

You can use https://view.qiime2.org to display QIIME 2 artifact and visualizations files content. Thus,  you can share the data with collaborators who do not have the program installed.

---
## Plugins

Analyses in QIIME 2 are performed using what are called plugins. To perform the desired analyses it is necessary to install the appropriate plugins. For example, if you want to demultiplex raw readings, you must use the q2-demux plugin, or if you want to perform analysis of alpha and beta diversity you can use the q2-diversity plugin.

It is advisable to visit the [plugin availability page](https://docs.qiime2.org/2020.11/plugins/available/) to look for existing plugins and the [future plugins](https://docs.qiime2.org/2020.11/plugins/future/) page to keep track of what is being developed.

# Information about the data to analyze in this practice

To demonstrate the potential of this pipeline I have downloaded the sequencing data from a study that  intend to evaluate host genotypes and soil type impacts on soybean rhizosphere microbiome assembly. To achieve this goal,  6 soybean cultivars were grown in two different soil types in the greenhouse. At flowering stage, rhizosphere samples were collected and DNA were extracted using MoBio soil DNA extraction kit. 16S rRNA gene amplicon sequencing were used to profile microbial community composition and structures

---
**Starting dataset**

    Fastq folder: folder with paired end raw readings in fastq format
    SraRunTable.xlsx and metadata: information of the content of each file
    primers.txt: information on the primers used in PCR and the region they amplify
    samplemanifest: list of files used for this tutorial

---

# Pipeline

In the diagram below (https://docs.qiime2.org/2020.11/tutorials/overview/#let-s-get-oriented-flowcharts) you can find the basic pipeline

<a href="url"><img src="https://docs.qiime2.org/2020.11/_images/overview.png" align="center" height=471 width=797>

Reminder. Whenever we are going to use the tools of QIIME 2 we must activate its environment with the following command.



    source activate qiime2-2020.11


2020.11: refers to the QIIME2 version we are going to use.

## Importing samples

QIIME 2 allows you to import the samples one by one but it is more convenient to import the sequences using a "Manifest" file that indicates the location of each file and the identifier of the corresponding sample. In our case we assume that the sequences are in the fastq directory and the Manifest file is "samplemanifest". 

    sample-id,absolute-filepath,direction
    # Lines starting with '#' are ignored and can be used to create
    # "comments" or even "comment out" entries
    SRR6866880,$PWD/fastq/SRR6866880_1.fastq,forward
    SRR6866881,$PWD/fastq/SRR6866881_1.fastq,forward
    SRR6866880,$PWD/fastq/SRR6866880_2.fastq,reverse
    SRR6866881,$PWD/fastq/SRR6866881_2.fastq,reverse

To generate the first artifact with the reading sequences we execute the following command:

    qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' \
                       --input-path samplemanifest \
                       --output-path paired-end-demux.qza \
                       --input-format PairedEndFastqManifestPhred33

It is useful to generate a summary of the import process. In this way we can check how many sequences were obtained per sample and also it provides a distribution chart of the qualities of the sequence by position (similar to the one obtained with Fastqc). To get it we execute the following command.

    qiime demux summarize --i-data paired-end-demux.qza --o-visualization paired-end-demux.qzv

You can view the .qzv files using the plugin tools view. The command will open a tab in the browser with the content of the .qzv file. Alternatively, you can use the https://view.qiime2.org page to view the content.

    qiime tools view paired-end-demux.qzv

## Metadata file

Each sample is usually associated with experimental metadata (e.g. treatment, replication, type of organism, etc.). In order for QIIME 2 to be successful in matching the samples with their metadata, we need to prepare a metadata file. This information is stored in a tabular text file, in which the first line indicates the different fields (sample name, treatment, replication...), the first column corresponding to the name of the sample. Next you can see the content of the metadata file that we are going to use in practice:

    #SampleID	Bases	Bytes	collection_date	env_biome	env_feature	env_material	Host	Strain_replicate	Plant	Source	     Sample_Name	Instrument	lat_lon	Library_Name	LibraryLayout	LibrarySelection	LibrarySource	Organism	replicate	   SRA_Study	BioProject	BioSample	Experiment
    SRR7265256	39369745	23864338	05-Sep-2016	Greenhouse	Pot	Rhizosphere	Soybean	SOJ_01	SOJ	Agr	AgCV501	Illumina MiSeq	35.90 N 83.96 W	Ag_CV5_1_S33_L001_R1_001	PAIRED	PCR	METAGENOMIC	plant metagenome	CV5_01	SRP149820	PRJNA474716	SAMN09371320	SRX4169424
    SRR7265285	46541724	29150348	26-Aug-2016	Greenhouse	Pot	Rhizosphere	Soybean	DRT_03	DRT	For	ForCV203	Illumina MiSeq	36.01 N 85.12 W	For_CV2_3_S59_L001_R1_001	PAIRED	PCR	METAGENOMIC	plant metagenome	CV2_03	SRP149820	PRJNA474716	SAMN09371364	SRX4169395

As you can see the first column is called #SampleID (# is optional) which is the term used to name the samples. And the rest of the columns indicate the different metadata. It is essential that this file has a suitable format. For that reason the QIIME 2 platform has developed a plugin called Keemei (https://keemei.qiime2.org/) that allows the use of Google Sheets to generate metadata files. Optionally you can use any spreadsheet program to generate the table and export it to text format using tabulators as a column marker.

## ASVs determination using DADA2

DADA2 is an R package designed to determine ASVs using the following steps.
1. Quality analysis to know the clipping threshold
1. Sequence filtering and trimming. It is convenient to ensure that the Paired End reads overlap at least 12 nucleotides and that the quality of the read does not fall below 25. Also, to avoid problems in the determination of chimeras it is convenient to eliminate the first nucleotides as they will normally correspond to the primers that have been used in the 16S amplification.
1. Determination of the error pattern. As mentioned above, DADA will differentiate sequences that differ by only one nucleotide as different ASVs. Therefore, it is convenient to train the algorithm with a percentage of the reads to determine the variations by transition (changes of a purine nucleotide for another purine) or by transversion (a purine base for another pyrimidine base or vice versa) depending on the quality of the sequence.
1. Determination of reads with distinctive sequences
1. Paired-ends joining (so far we have analysed Forward and Reverse sequences separately).
1. Elimination of chimeras. Chimeric sequences are identified if they can be exactly reconstructed by combining a left and a right segment from two more abundant "parent" sequences (this is why it is important to remove the oligonucleotides from the primers, to avoid false positives).

All these steps are executed in QIIME2 with a single command:

    qiime dada2 denoise-paired \
      --i-demultiplexed-seqs paired-end-demux.qza \
      --p-trim-left-f 23 \
      --p-trunc-len-f 265 \
      --p-trim-left-r 21 \
      --p-trunc-len-r 220 \
      --o-representative-sequences rep-seqs.qza \
      --o-table table.qza \
      --o-denoising-stats stats.qza \
      --p-n-threads 2 \
      --p-n-reads-learn 15000

Where:

* --i-demultiplexed-seqs paired-end-demux.qza: artifact name with sequences.
* --p-trim-left-f 23: number of nucleotides to be trimmed by 5' in Forward reads
* --p-trunc-len-f 265: position from which we trim the Forward reads
* --p-trim-left-r 21: number of nucleotides to be trimmed by 5' in the Reverse reads
* --p-trunc-len-r 220: position from which to trim the Reverse reads
* --o-representative-sequences rep-seqs.qza: name of the output file where the sequences of each ASV are stored
* --o-table table.qza: name of the output file name of the table where the abundance of each ASV per sample is stored
* --o-denoising-stats stats.qza: name of the output file of the table where the information about the evolution of the process is stored
* --p-n-threads 2: number of processes that can run in parallel
* --p-n-reads-learn 15000: number of sequences that will be used to determine the error rate (the higher the number, the better the model but the longer the computation time, 25% of the total number of sequences may be enough).

We can visualise the results by running the following commands:

    qiime metadata tabulate \
      --m-input-file stats.qza \
      --o-visualization stats.qzv

    qiime feature-table summarize \
      --i-table table.qza \
      --o-visualization table.qzv \
      --m-sample-metadata-file metadata

    qiime feature-table tabulate-seqs \
      --i-data rep-seqs.qza \
      --o-visualization rep-seqs.qzv

But instead of using this commands I prefer to run DADA2 in  R from the very beginning so we are going to follow the protocol you can find in this file [dada.rmd](https://github.com/migred/ITC2021/blob/main/qiime2/dada.rmd)

## Importing data from DADA output into QIIME2

As output of the script in R we get three files:

1. rep-seqs.fna: containing the nucleotide sequences of each ASV
1. seqtab-nochim: table containing the abundance of ASVs in each sample
1. stats.txt: a log table showing how the reads have been filtered in each step

To follow with the analysis we must convert the sequences file and the abundance file in artifact files so that we can use them in QIIME2. To convert the sequences we have to use the command qiime tools import (don't forget to activate qiime2 environment in terminal):

    qiime tools import \
          --input-path rep-seqs.fna \
          --type 'FeatureData[Sequence]' \
          --output-path rep-seqs.qza

As we are introducing ASV sequences the --type argument must be 'FeatureData[Sequence]'.

Before importing the table of ASVs we have to modify a little bit the file.
  
    echo -n "#OTU Table" | cat - seqtab-nochim.txt > biom-table.txt

With this pipe we send to the standar input a line containing "#OTU Table", then we add the content of seqtab-nochim.txt and finally we save it as biom-table.txt. Use the command head to compare seqtab-nochim.txt and biom-table.txt

TTables, especially those containing large amounts of data, are not easily interpretable by computers. To speed up access to them and quick retrieval of data, we have to index them. Biom type files are just that, small databases where the abundance data of each ASV in each sample is organised. Let's convert our table into such a file using the biom command.

     biom convert -i biom-table.txt -o table.biom --table-type="OTU table" --to-hdf5

As output we get the file table.biom with the information organized for QIIME2. I know that I am using "OTU table" instead of "ASV table" but it is a standard. 

Now we are in conditions to import our ASVs table into QIIME2.
    
    qiime tools import \
          --input-path table.biom \
          --type 'FeatureTable[Frequency]' \
          --input-format BIOMV210Format \
          --output-path table.qza

In this case in the --type argument we are indicating the nature of the date (a frequency table). Here feature is a synonym for ASV.

Once we have the artifact we can get the visualizaton files using the command qiime feature-table.

    qiime feature-table summarize \
          --i-table table.qza \
          --o-visualization table.qzv \
          --m-sample-metadata-file metadata

    qiime feature-table tabulate-seqs \
          --i-data rep-seqs.qza \
          --o-visualization rep-seqs.qzv

For the ASVs table we have to introduce as argument the metadata file so QIIME2 can separate properly the ASV among samples. Let's have a look to table.qzv and rep-seqs.qzv.

## Removal of singletons and low-frequency ASVs (optional)

Based on the above visualisation, a threshold can be set to determine how frequent an ASV has to be (and optionally how many samples must have the ASV) to keep it from the results tables. One of the possible options would be to eliminate those ASVs that have a frequency below 0.1% of the mean depth. This threshold would exclude those ASVs that are due to Illumina sequencing errors (0.1% of reads). To calculate the threshold, find the mean frequency per sample, multiply that value by 0.001 and round the result. For instance, if the average frequency is 7206 reads and the cut-off would be 7. 

To filter the table we are using the command qiime feature-table filter-features:

    qiime feature-table filter-features --i-tabletable.qza \
                                        --p-min-frequency 7 \
                                        --p-min-samples 1 \
                                        --o-filtered-table table_filt.qza

In --p-min-frequency we must introduce our threshold and in --p-min-samples we introduce the minimum number of samples that a feature must be                       observed in to be retained (if we shift the value to 2 we can remove singletons).

Since the nucleotide sequences of the ASVs are in another artefact (rep-seqs.qza) it is appropriate to exclude low frequency ASVs from the representative sequences file.

