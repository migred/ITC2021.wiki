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