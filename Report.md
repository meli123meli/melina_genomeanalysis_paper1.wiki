The work of this repository is based on the paper **"RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium_ during growth in human serum"** (by Xinglin Zhang1,2, Vincent de Maat2, Ana M. Guzmán Prieto2, Tomasz K. Prajsnar3, Jumamurat R. Bayjanov2,
Mark de Been2, Malbert R. C. Rogers2, Marc J. M. Bonten2, Stéphane Mesnage3, Rob J. L. Willems2
and Willem van Schaik2,4*).

The above paper is discussing how the gut commensal _Enterociccus faecium_ can not only infect immunsuppressant humans, but also enters their blood stream, and is resistant to several antibiotics. The authors used several bioinformatic methods to assemble the genome of strain E745, and subsequently analyzed RNA and transposons to evaluate which genes enable this bacteria's survival in the human blood stream. This is important for getting a better understanding of the organism and subsequently for helping patients in the future.  
In the following, part of the paper's provided raw data were used in order to perform similar analysis and compare some of the results, aiming to answer the question of which genes help this bacteria to survive in the human blood stream. 

_The code used to perform the analyses below is found in <a href="https://github.com/meli123meli/melina_genomeanalysis_paper1/tree/main/codeclean"> codeclean </a>._ The batch scripts are numbered from 07 to 19.
_The questions from the manual are answered respectively in flow text or under the "Questions" sub-header._  


# Mandatory Analysis
The mandatory analysis was performed with the software found in the <a href="https://github.com/meli123meli/melina_genomeanalysis_paper1/wiki/Project-Plan"> Project Plan </a>.


## 1 Genome Assembly

As a first step to understand the adaptation mechanism of _E. faecium_ to the human blood stream, it is helpful to assemble the organism's genome. It can later serve as a reference when analyzing RNA samples to learn which genes could have lead to the adaptation to the environment.

### _Method "Canu"_
The following script was run to obtain the final data: `07_genome_assembly.sh` .

According to the student manual, the "Canu" software is a _de novo_ whole genome shotgun assembler, which is used primarily for longer reads. Here, PacBio reads were used as raw data input. They originated [?] No trimming was performed prior to the assembly run. The script created several output files, some content will be discussed below. Running this assembly software consists among others of the steps correction and trimming. The program provides an error rate output and information about the final contigs.

### _Results and interpretation_

Accessing the report file with `less Efacium_g_assembly_08-04-2022-try01.report` provides insights in the DNA assembly. The figures below show the upper and lower half of the histogram regarding the read size.

![grafik](https://user-images.githubusercontent.com/98013948/168477175-35a28530-eb5a-4e0f-8f28-defd4079402d.png)
![grafik](https://user-images.githubusercontent.com/98013948/168477283-09cddaf7-37c1-4e1f-8b9b-8ebf39edb1d5.png)

100836 reads were found in total. The histogram shows that many input reads had a length in the range of 1000-2000 base pairs, while also showing few longer reads with a maximum read length ranging 22756-23199 base pairs.  
Running of the canu software also includes a trimming step as visible in the figures below.

![grafik](https://user-images.githubusercontent.com/98013948/168478406-ebd4e8d3-427b-44fb-921d-6dc7e81264f8.png)
![grafik](https://user-images.githubusercontent.com/98013948/168478443-8673894e-5230-4967-a663-a0d25ff83fa1.png)

Mainly reads of medium length were trimmed. In the end, the program had created 8 contigs, see figure below.

![grafik](https://user-images.githubusercontent.com/98013948/168478942-5504f715-6690-4d86-a677-ea1119f811d9.png)

The total length is with slightly above 3 mega base pairs similar to the reference genome from the paper. 


## 2 Assembly Evaluation

In order to check whether the assembled genome has sufficient quality for later steps, the quality of the genome assembly output from the previous step needs to be evaluated.

### _Method "QUAST"_ 
With the script `08_assembly_evaluation.sh` the program QUAST was run to perform the named assembly evaluation. The software takes the previous genome assembly .contigs.fasta file as an input, as well as a reference genome. The latter had been downloaded from NCBI and derived from the _Enterococcus faecium_ species, however it was not the exact same strain as used in the paper. QUAST produces among others a report.pdf file, which was downloaded and of which parts are shown and interpreted in the next section.

### _Results and interpretation_

According to the extrated table from report pdf (displayed below), there were 9 contigs in the assembly, compared to the genome assembly report, which claimed 8 contigs. The longest contig is with an approximate length of 2.7 mb not much shorter than the total genome length of ca. 3.1 mb length or the reference genome length of 2.9 mb. The N50 is the same value as the longest contig.

![grafik](https://user-images.githubusercontent.com/98013948/168484034-cdf19de4-930b-4dc8-8b04-640b83815988.png)
![grafik](https://user-images.githubusercontent.com/98013948/168484055-6d976da3-11de-4488-b30d-9753a9190197.png)


The report file compares among others the GC content of the assembled genome and the reference genome. From the table it looks like the GC content of assembled genome and reference genome are very similar (37.79 % vs 37.88 %). The GC contents could be more alike when looking at the figure below, though a certain dissimilarity could be due to the fact that the reference genome derived likely from a different _E. faecium_ strain.

![grafik](https://user-images.githubusercontent.com/98013948/168483467-a42127ba-b105-4445-b773-2bf677b582e8.png)

QUAST also found a few misassemblies, where the genome was either relocated, translocated or inverted. Again, this finding could be based on comparing to a different strain's genome. 

![grafik](https://user-images.githubusercontent.com/98013948/168483659-c3a7e71f-7c8e-4061-b4d6-4673d89776ce.png)




## 3 Genome Annotation

After the genome assembly had been checked and considered sufficient, in a next step, the genome was annotated by usage of the software "Prokka".

### _Method "Prokka"_ 
Prokka is - according to the student manual - a software pipeline specifically suitable for annotating prokaryotic genomes, in which the software generates an output regarding both structure and function of the input genome. Here, the batch script `09_genome_annotation.sh` was run. The software takes the contigs.fasta file from the assembly as an input. It allows to specify among others genus, species and strain of the organism, and uses its prokka library for the annotation process. The output files I focused on here were the .ffn and .gff files, in connection with the visualization tool "artemis".


### _Results and interpretation_
Visualization of the annotation with artemis via `art g_annotation_21_04_2022_try01.gff` allows to sideways scroll along the annotated genome (see below):

![grafik](https://user-images.githubusercontent.com/98013948/168566326-eb5a26f5-a7c0-4ab8-a101-be23d0159f5b.png)

The output shows that prokka was able to find and name genes on both strand directions. There is three lines for the forward strand, for each coding frame, and three for the reverse strand.

When looking at this file `less g_annotation_21_04_2022_try01.ffn`, the genes found and annotated in the bacteria are displayed. In total, the software found 3207 genes, including genes encoding for "hypothetical proteins".
`less g_annotation_21_04_2022_try01.txt` provides the following output:  

![grafik](https://user-images.githubusercontent.com/98013948/168771202-91da72e9-525c-4c7c-bccf-26a9de9a172c.png)

Once more there are the 9 found contigs listed, as well as for example the number of 3118 coding sequences.
Generally, the anntotation process seems reasonable enough to continue the next steps and check the assembled file for a synteny comparison as well.


## 4 Synteny comparison

To evaluate whether the assembled genome had a similar synteny as the reference genome, meaning for example whether longer sequence parts were inverted or not, a blast search and graphic comparison can be performed.

### _Method "Blastn" and "act"_ 

THe method allows to compare the aligned genome with a reference genome from NCBI. The batch script `10_synteny_comparison.sh` and `10_synteny_comparison_02.sh` (different output formats respectively) were run: As a query, the .contig.fasta file from the assembled genome is used, the reference genome is used to create a database. Different output formats can be chosen. Blastn is part of BLAST, a "local alignment algorithm", with which here a nucleotide query, the assembled genome, is compared to a database, here the reference genome.
 
For visualization, the "Artemis Comparison Tool (ACT)" can be used. According to the student manual, it is used to graphically compare two or more DNA sequences (from BLAST) pairwise with each other. Three files had to be chosen after the program had been started via module loading and `act`, `Efacium_g_assembly_08-04-2022-try01.contigs.fasta` and `GCF_009734005.1_ASM973400v2_genomic.fna` as the sequence files, `10_synteny_blast_27-04-2022_02.out` for the comparison. 


### _Results and interpretation_

`less 10_synteny_blast_27-04-2022.out` gives the following output (output format 7):  

![grafik](https://user-images.githubusercontent.com/98013948/168778593-0c4e7c2a-7799-49dc-a7e1-34e698d38900.png)

`less 10_synteny_blast_27-04-2022_02.out` reveals the following (output format 6):  

![grafik](https://user-images.githubusercontent.com/98013948/168777307-f7779d08-f5ed-4685-9185-c9f9ed507023.png)

The two outputs show the same results, just with different amount of information provided in the header. In total 5564 hits were found.
The headlines used are the following: "Fields: query acc.ver, subject acc.ver, % identity, alignment length, mismatches, gap opens, q. start, q. end, s. start, s. end, evalue, bit score". From this, a high identity  and low e-value are of particular interest. The most upper match in the first output  has 99.984 % identity, an alignment length of 137662 basepairs, and only 5 mismatches. The e-value is with "0" really low, even though I assume the real e-value is slightly above 0 and such a small number just can't be displayed by the software.

In a second step of synteny comparison, the self-assembled genome and the reference genome were graphically compared with `act`. The reference genome is on top, the .contig.fasta file on the bottom. Certain regions of shorter length are overlapping. Red areas mean the matching regions are in the same order, blue means the order is reversed.

![grafik](https://user-images.githubusercontent.com/98013948/168815321-0c1f9845-5361-4d15-8bd6-3349d6006dfb.png)

When filtering out smaller regions, the overall picture looks a bit more matching between the two genomes.

![grafik](https://user-images.githubusercontent.com/98013948/168818115-2a890412-77bd-413b-ab99-912b4eac4738.png)

Even though the genomes are ordered quite different in many parts, overall the sequences seems to be present in the reference genome. The change of order can be explained by the fact that the reference genome is likely from a different strain.

### _Remaining Questions_

* How relevant is the output format that you choose?
* How do the resulting hits vary when you change the minimum e-value?
* How is the alignment score calculated?
* How important is the number of threads when you blast against a database, or against a particular sequence?


## 5 Reads Pre-processing

When using other software than prokka, where a certain processing of the raw data input is part of the pipeline, DNA sequence read quality needs to be assessed. Subsequently, sequence parts of bad quality are trimmed away, followed by another step of quality assessment. This is important, as bad sequences from the start will be a problem even in later analysis.  
As the software prokka had been used - with long PacBio reads as input data - trimming was not needed. However, to practice this essential step of input data preparation, the steps of quality assessment, trimming and another quality assessment were practiced with Illumina reads of the same bacteria organism.

### _Method "FastQC" and "Trimmomatic"_
The student manual describes the software FastQC as a software one can use to investigate the quality of short reads which originate from high throughput sequencing, with an output report file for visualization of different quality aspects. Here, different components of the output report are displayed in a table and discussed. The scripts `11_FastQC_bef-trim.sh` and `13_FastQC_after_trim.sh` were ran, the first before trimming, the latter after trimming.
Trimmomatic is described by the student manual to be used to trim and crop data from Illumina and to remove adapters, and it is considered to be fast. One needs to keep in mind that the order of filter step settings put in the script matters. The script `12_Trimmomatic.sh` was run in this step.

### _Results and interpretation_

In the following table, "F" stands for "forward", "R" for "reverse". The table only contains parts of the result files.  

|   **Step**                        | **Before Trimming** | **After Trimming Paired** | **After Trimming Unpaired** |
|:---------------------------------:|:-------------------:|:-------------------------:|:---------------------------:|
| **Sequence length F**             |   90                |         36-90             |        36-90                |  
| **Sequence length R**             |   90                |         36-90             |        36-90                |
| **Sequence length distribution F**| ![grafik](https://user-images.githubusercontent.com/98013948/169254061-1c9027f0-7467-48b2-8d81-ecbc89b02f15.png)| ![grafik](https://user-images.githubusercontent.com/98013948/169254167-d8da44a4-4682-4f64-8329-48e97ee2b7e1.png) | ![grafik](https://user-images.githubusercontent.com/98013948/169254255-ef1ce287-13c8-4983-a385-f138e97b83a9.png) |
| **Sequence length distribution R**|![grafik](https://user-images.githubusercontent.com/98013948/169250601-afa916b3-7589-4c0e-941a-72b42cc473cd.png)| ![grafik](https://user-images.githubusercontent.com/98013948/169251181-8f2da12b-93bd-4a34-ae02-e16e2ede2831.png) | ![grafik](https://user-images.githubusercontent.com/98013948/169250884-51e01e55-a20c-4028-ac7b-03d9eb92e558.png) |
| **GC % F**                        |   37                |         37                |        37                   |  
| **GC % R**                        |   37                |         37                |        **35**               |
| **Per sequence GC content F**   |![grafik](https://user-images.githubusercontent.com/98013948/169255491-f8f991df-4bba-4dda-9348-2c11c371c985.png)|![grafik](https://user-images.githubusercontent.com/98013948/169255605-3213373e-afe3-477a-963b-c4377c9c5c82.png) |![grafik](https://user-images.githubusercontent.com/98013948/169255711-7295a634-337f-4669-bff8-7985f83a6f18.png) |  
| **Per sequence GC content R**   |![grafik](https://user-images.githubusercontent.com/98013948/169256043-788cc7e7-cf83-4d17-9053-a0d7b9461e22.png)|![grafik](https://user-images.githubusercontent.com/98013948/169256161-7e049cfa-f82d-403d-bdc6-f00314349ed4.png) |![grafik](https://user-images.githubusercontent.com/98013948/169256281-83b49934-8717-42a6-819b-daeaece6f1fb.png) |  
| **Per base sequence quality F**   |![grafik](https://user-images.githubusercontent.com/98013948/169040759-29e8df52-2c6d-43ba-a195-4c026dee9c7d.png)  |  ![grafik](https://user-images.githubusercontent.com/98013948/169043000-0d962c10-9217-4d5a-bfe4-d2568fabd512.png)  | ![grafik](https://user-images.githubusercontent.com/98013948/169043590-c8443c32-824d-471e-8820-a4c60c2de398.png) |  
| **Per base sequence quality R**   | ![grafik](https://user-images.githubusercontent.com/98013948/169045784-c7977d3c-4e2e-4571-a80f-864f9a2a84c8.png) | ![grafik](https://user-images.githubusercontent.com/98013948/169046028-89f5c3fa-d59f-46ca-a09f-1888c6d41938.png) | ![grafik](https://user-images.githubusercontent.com/98013948/169046312-696b326c-c012-4070-8801-f2452cf03f9c.png)|
| **Total sequences F** | 1666667 | 1594591 | 70971 |
| **Total sequences R** | 1666667 | 1594591 | 432   |
 
As visible in the table above, the sequence length is reduced in all trimming conditions. The sequence length distribution changed. Before the trimming, sequences had a length of 90, after trimming some previously longer sequences were shortened.  
The GC content remained unchanged, as expected, with the exception of the trimmed unpaired result (R), were the GC content was reduced by 2 %. The per sequence GC content curve also looks less smooth in that case.  
When comparing the per base sequence quality, the forward sequence already had a good quality before trimming in contrast to the reverse sequence, where the quality was lower in the later reads. Trimming with paired reads reduced the variance in both strands, and increased the quality for the reverse strand reads. However, the unpaired reads trimming reduced quality of the already good forward reads, whereas it improved the later reads quality of the reverse strand.  
The number of sequences is reduced from ca. 1.67 million in both strands to 1.59 million for the paired reads trimming, whereas for the unpaired the number was reduced by a much larger margin: For the forward strand, ca. 71.000 sequences remaind, whereas for the reverse strand it was only 432, which probably explains why the results for this one case are so different from the rest. I would assume, that the lack of many sequences leads to different contig and assembly results, and the lack of detecting many genes in the annotation would follow.
Overall, trimming seemed more successful when using the paired reads, and lead to a more consistent result especially for the reverse strand. However the unpaired read process lead to lot of variation in the plots compared to the rest and should not be used in later analysis. Generally, I would have continued with the results of the paired reads trimming, but maybe would have dived deeper into further settings possible in the trimming to customize it better. 

### _Remaining questions_
* What do the LEADING, TRAILING and SLIDINGWINDOW options do?


## 6 RNA sequence alignment

For answering the question of this work, which genes might have contributed to adapation of the bacteria to survival in human serum, one needs to align reads against a reference. Subsequently, this can be used for investigating differential expression of genes at a later step. 

### _Method "bwa" and "samtools"_
With BWA, sequences can be mapped against a reference (assembled) genome, assuming no introns are in the sequences (student manual). Thus, it is suitable for the bacteria sequences of this project. The script `14_bwa.sh` was run:  
In a first step, an index file for the assembled genome was created. RNA sequences from two different conditions, "BH" and "Serum" (trim-paired), were used, with three biological replicates, and a forward and reverse file per each replicate, thus it was 12 files as input.  
After running BWA on the input, subsequently, each sam file was sorted via samtools by position, and as sam files are very large, bam files were created.  
BH stands here for "brain heart infusion broth" (BHI in the paper), it is supposed to provide an optimal growing condition for the bacteria. "Serum" is the human blood serum, in which _E. faecium_ can survive even though conditions are not optimal in many regards. The idea is to find out differences in the gene expression between bacteria of the two conditions.

### _Results_
As a final output, 6 bam files were generated, from 3 biological replicates per condition. Bam files are binary and for the human eye unsuitable for visualization without further steps. Here, they will serve as input files for htseq in the next step.


### _Remaining questions_

* What percentage of your reads map back to your contigs? Why do you think that is?
* What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
* What percentage of reads map to genes?
* How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
* What do you interpret from your read coverage differences across the genome?
* Do you see big differences between replicates?

- What is the structure of a SAM file, and how does it relate to a BAM file?
- What is the structure of vcf and bcf files?
- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the fastq quality?
- How are these variants distributed along the genome?


## 7 Differential expression analysis - RNA

With BWA, the RNA reads have been mapped to the reference genome - the assembled genome from the first step. 

### _Method "Htseq" and "DESeq2"_
To investigate the differential gene expression, the software htseq counts the previously mapped RNA reads. The script `15_htseq.sh` was run: One of the inputs, the gff file, the annotated genome, needed to be adjusted, meaning the nucleotide sequence had to be removed. Indices for the previously created bam files were made and several parameters had to be set for the counting step. Among others, file specific features of the annotation file, such as forward and reverse strand, the bam format, and the fact that the bam files had been sorted by positions, had to be added to the script.  
The created output files were downloaded. DESeq2 and dependent R-packages were installed, loaded, and the code found in `16_DESeq2_analysis.R` was used to investigate the log2fold change. Additionally, the five most upregulated and downregulated genes were noted.

### _Results and interpretation_

Two conditions were compared - growth in human blood serum or broth.

![grafik](https://user-images.githubusercontent.com/98013948/168802770-db48647b-68b8-48d3-99a5-f55c7b95a2a9.png)
![grafik](https://user-images.githubusercontent.com/98013948/168802942-4f5fc479-db75-418b-a5ac-1b2c469e9fa2.png)

The most up- and downregulated genes noted were searched for in the gff file and monitored in the table below:  

| **Name in htseq** | **Name from gff**                                        | **approximate log2FoldChange** | 
|:-----------------:|:--------------------------------------------------------:|:------------------------------:|
| EFEADKAH_00588    | Phosphoribosylformylglycinamidine synthase subunit PurS  |         9.34                   | 
| EFEADKAH_00587    | Phosphoribosylformylglycinamidine synthase subunit PurQ  |         9.17                   | 
| EFEADKAH_00589    | Phosphoribosylaminoimidazole-succinocarboxamide synthase |         9.00                   |
| EFEADKAH_00586    | Phosphoribosylformylglycinamidine synthase subunit PurL  |         8.92                   |
| EFEADKAH_00585    | Amidophosphoribosyltransferase                           |         8.79                   |
| EFEADKAH_00193    | Tagatose-6-phosphate kinase                              |        -6.02                   |
| EFEADKAH_00839    | Acyl carrier protein                                     |        -5.70                   |
| EFEADKAH_00838    | Malonyl CoA-acyl carrier protein transacylase            |        -5.64                   |
| EFEADKAH_00194    | PTS system fructose-specific EIIABC component            |        -5.50                   |
| EFEADKAH_00837    | 3-oxoacyl-[acyl-carrier-protein] reductase FabG          |        -5.49                   |

All the gene up- or downregulations shown in the table (and red dots in figure below) are significant. It appears that - similar to the findings in the paper - most of the shown upregulated genes are involved in purine biosynthesis (search the named upper gene names in UniProt https://www.uniprot.org/ ), apparently PurS, PurL and PurQ are interacting with each other. The downregulated gene Tagatose-6-phosphate kinase is involved in carbohydrate metabolism, the Acyl carrier protein is involved for example in fatty acid synthesis.  
The graphic below emphasizes that there is a large amount of genes whose expression patterns change depending on the growing condition of the bacteria. For future studies, it would be interesting to filter more than just the top five and lowest five genes, and additionally see which families they belong to and if there are any further trends. 

![grafik](https://user-images.githubusercontent.com/98013948/168803463-930fdd7b-4f7d-4d59-b5f3-f9ff36549e41.png)

The graph above  shows that many genes are expressed differently between when the bacteria grows in BHI broth or human serum. Red dots indicate significant differences in gene expression, black dots insignificant differences.


### _Remaining questions_
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?
- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?
- Do you need a normalization step? What would you normalize against? Does
DESeq do it?
- What would you do to increase the statistical power of your expression analysis?
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data?



# Additional Analysis

As the paper had analyzed the gene expression of _E. faecium_ both by looking at RNA sequences and by checking the location of transposons in the genes, I thought it would be interesting to learn more about this "Tn-seq" method, to learn more about this concept, and to compare the results of both methods to each other.

## 8 Transposon analysis

### _Method "BWA" and "samtools" and "Htseq" and "DESeq2"_
The methods used are similar to what was described in section 6 and 7. ´The batch scripts `17_bwa_tn.sh` and `18_htseq_tn.sh` were run, the code in R studio is saved in the file `19_DESeq2_Tn.R`. Instead of using the RNA sequences as in step 6 and 7, the RNA sequences [processed as the following see paper]

### _Results and interpretation_

In the table below, the results created in R studio with `19_DESeq2_Tn.R` are summarized. None of the differences in gene expression were significant, as only black dots are shown in the graphs and the log2FoldChange row reveals that p-values were either NA or too high. 

| **Conditions** | **Serum and BHI**                                        | **Serum and HSerum** | 
|:-----------------:|:--------------------------------------------------------:|:------------------------------:|
| **Summary**    |![grafik](https://user-images.githubusercontent.com/98013948/168805577-bdd1e452-87dc-4f46-b41e-edae96dd922e.png) |![grafik](https://user-images.githubusercontent.com/98013948/168805407-56148e02-4632-4761-8b2f-5b34c71672b8.png) | 
| **log2FoldChange** |![grafik](https://user-images.githubusercontent.com/98013948/169364917-607e252e-e6d4-4370-862b-95cd6638ba3b.png) ![grafik](https://user-images.githubusercontent.com/98013948/169365449-5e277917-d3ed-4151-80a6-271909abca9d.png) |  ![grafik](https://user-images.githubusercontent.com/98013948/168805073-ac061ef1-6a30-4c00-9d61-3dc3dc530aed.png) ![grafik](https://user-images.githubusercontent.com/98013948/168805151-81b0eab5-b1b6-4507-a02d-60ee99990618.png)  | 
| **Graph** | ![grafik](https://user-images.githubusercontent.com/98013948/168804200-713d5639-96b3-4099-a970-17fe1aa67772.png) |![grafik](https://user-images.githubusercontent.com/98013948/168804444-8c1fc282-3261-43c7-b465-eac591f723d7.png)  |

An explanation for this could be maybe a lower amount of reads, thus higher p-values. The authors also used other methods.  

Most of the (unsignificant) top up- and downregulated genes from the table above are listed as hypothetical proteins. One could search the sequences in a database to figure out if their function has been noted somewhere, however for now I focus on the few genes which were annotated in the results, (1) is condition BHI Serum, (2) is condition Serum Hserum:  
| **Name in htseq**   | **Name from gff**                                 | **approximate log2FoldChange** | 
|:-------------------:|:-------------------------------------------------:|:------------------------------:|
| EFEADKAH_01144 (1)  | Ribosomal large subunit pseudouridine synthase B  |    23.04                       |
| EFEADKAH_02705 (1)  | IS1595 family transposase ISCco3                  |   -22.21                       |
| EFEADKAH_01144 (2)  | Ribosomal large subunit pseudouridine synthase B  |    23.46                       |
| EFEADKAH_02513 (2)  | putative succinyl-diaminopimelate desuccinylase   |    21.94                       |
| EFEADKAH_00235 (2)  | Protein YhgF                                      |    -8.84                       |




# Final Remarks and Conclusion
The RNA expression analysis lead to similar conclusions as the paper, such as that genes involved in metabolism and purine synthesis play a role in the adaptation of _Enterococcus faecium_ to the human serum. 





