## Overview
This project is based on paper 1 of the course Genome Analysis, "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium_ during growth in human serum" by Xinglin Zhang1,2, Vincent de Maat2, Ana M. Guzmán Prieto2, Tomasz K. Prajsnar3, Jumamurat R. Bayjanov2, Mark de Been2, Malbert R. C. Rogers2, Marc J. M. Bonten2, Stéphane Mesnage3, Rob J. L. Willems2 and Willem van Schaik2,4*

The aim of this project is to investigate which genes might have lead to the named _Enterococcus faecium_ strain's adaptation to a human blood environment. To reach that goal, the provided DNA reads of the bacterium _Enterococcus faecium_ strain are assembled to a genome. The work will further include steps of quality assessment, practicing of trimming, visualization of results. To gain knowledge about which genes might have lead to a better survival of the strain in human blood, RNA sequences will be compared to evaluate gene expression differences.


## Software and time estimates

The following table contains the software I plan to use for different steps and estimates from the student manual about how long each step should take.

|Step                     |Software           |Input Data      |Output Data      |Time Estimate|
|:-----------------------:|:-----------------:|:--------------:|:---------------:|:-----------:|
|Genome Assembly          |Canu               |DNA reads (PacBIO)    |Assembled genome file|4.5 h (1 core)|
|Assembly Evaluation      |Quast/MUMmerplot   |Assembled Genome	file, reference genome |Result pdf	         |15 min (1 core)/5 min (1 core)|
|Structural and functional annotation	|Prokka	|Assembled genome       |Annotated genome file	|5 min (1 core)|
|Synteny Comparison (Homology Search)	  |Blastn (and Act for visualizing result)	       |Assembled annotated genome file, Reference genome from NCBI	|Alignment result | few minutes|	
|Reads Pre-processing (Quality Check Before)            |FastQC	      |DNA (Illumina)    |HTML file with quality (download, view locally)           |15min|
|Reads Pre-processing (Trimming)                 |Trimmomatic        |DNA (Illumina)    |trimmed DNA (Illumina) |50 min per file|
|Reads Pre-processing (Quality Check After)	          |FastQC             |Trimmed DNA (Illumina)|HTML file with quality (download, view locally)       |15min|
|RNA Sequence Alignment	  |BWA for mapping	              |Assembled DNA, RNA data |Alignment result	|30 min (paired-end reads, 1 core), 15 min (single reads, 1 core)|
|Differential Expression Analysis |HtSeq      |Alignment result (with mapped RNA)       |RNA counts    | 2-7h (Paired-end reads)|
|Differential Expression Analysis |Deseq2 (R) (and HTSeq, not R)	|RNA counts	|R plot, Differential expression          |varies|


## Time plan

The time plan is based on the milestones and suggestions from the student manual of this course. The most time consuming steps are the genome assembly and the run of htseq. 

![grafik](https://user-images.githubusercontent.com/98013948/160607306-42b0a9fd-29b7-42a3-99d7-2d77972c9997.png)





## Data management plan
For organizing my files, I will follow a similar structure as suggested in the student manual. I will keep my raw data in a separate folder, and also create folders for the used code and results. I will likely add the data to the folder names, maybe also add descriptive files into the respective folders where I summarize information about the data. 
