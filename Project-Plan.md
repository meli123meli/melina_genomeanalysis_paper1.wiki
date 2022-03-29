answered questions inserted here (not necessary to add them all, rather for us)
plus add excel time plan file

project goal

| Step     |  Software     |  Input Data | Output Data   |   Time   |
|:--------:|:-------------:|:-----------:|:-------------:|:--------:|

|Genome Assembly	|Canu	|DNA (PacBIO)	|Assembled genome	|4.5 h (1 core)|
Assembly Evaluation	Quast/
Mummerplot	Assembled Genome	Result	15 min (1 core)/5 min (1 core)
Structural and functional annotation	Prokka	Contigs	Annotated genome	5 min (1 core)
Synteny Comparison	Blastn
Act for result	Annotated genome	Alignment result	
Quality Check
Trimming
Quality Check	FastQC
Trimmomatic
FastQC	DNA (PacBIO)
DNA (PacBIO)
Trimmed DNA (PacBio)	Result
Trimmed DNA
Result	15 min
50 min per file
15 min
RNA Sequence Alignment	BWA	Assembled DNA
RNA data	Alignment result	30 min (paired-end reads, 1 core)
Differential Expression Analysis	HtSeq
Deseq2	RNA data	Visualization
R plot	2-7h (Paired-end reads)
