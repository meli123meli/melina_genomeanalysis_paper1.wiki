
## 2022-03-29
Prepared project plan (aim, software, time plan, data management)

```
mkdir genome_analysis
cd genome_anaysis
clone git https://github.com/meli123meli/melina_genomeanalysis_paper1.git
```

## 2022-03-30
understand how github works

set up folders and soft links
do not upload big data files to github
start analyses
Data on uppmax: proj/genomeanalysis2022

```
ssh username@rackham.uppmax.uu.se
cd genome_analysis
```
never ran these: mkdir raw_data ,but this way you remove a folder: rm -r raw_data

create a soft link from the project folder to my own raw_data folder
create the same folder structure as in student manual page 7
you create the entire folders in the github folder I cloned yesterday, BUT: I only push the code folder and maybe some results, never big files

```
cd melina_genomeanalysis_paper1/

mkdir analyses
mkdir code
mkdir data
cd data
mkdir meta_data
mkdir raw_data
mkdir trimmed_data
```

now finally create the soft link
example:
ln -s /proj/genomeanalysis2022/Genome_Analysis/Name_of_your_paper/raw_data/file ./raw_data/

```
ln -s /proj/genomeanalysis2022/Genome_Analysis/1_Zhang_2017/* ./raw_data/
```
Now create a batch job for running the genome assembly.
The code will be saved in the code folder under the name 01_genome_assembly.sh and the output file will saved in the analysis folder, subfolder 01_genome_assembly, subfolder 01_canu


```
cd ..
cd code
nano 01_genome_assembly.sh
```

now open new terminal, ssh
then reserve something
and then check how to specify the nano file


```
# the new terminal 
salloc -A uppmaxxxxx -M snowy -p core -n 2 -t 01:00:00 --reservation=xxxx
module load bioinfo-tools
module load canu
canu -help
#to find information for the batch script
```


now run the batch script in the code folder
```
sbatch 01_genome_assembly.sh
squeue -M snowy -u melinam
jobinfo -M snowy -u melinam
```


## 2022-03-31
I want to push my code from yesterday to github

```
# I am in the code folder
git add 01_genome_assembly.sh
git commit -m "first version batch script to run genome assembly"
git push origin master
```
This did not work so far

## 2022-04-01
Try to run assembly again, due to error message
Created a "new" batch script (copied the old one 01_genome_assembly.sh), removed reservation code and a "-" in a comment

```
cp 01_genome_assembly.sh 02_genome_assembly.sh
sbatch 02_genome_assembly.sh
```

Still problem, I renamed the job inside with a 02 inside

```
cp 02_genome_assembly.sh 03_genome_assembly.sh
sbatch -M snowy 03_genome_assembly.sh
```

Still invalid project

## 2022-04-02
still trying assembly. This time, add useGrid=false

```
cp 03_genome_assembly.sh 04_genome_assembly.sh
nano 04_genome_assembly.sh
sbatch 04_genome_assembly.sh
```

slurm-6107990.out, error with threads?
Try different project name instead

```
cp 03_genome_assembly.sh 05_genome_assembly.sh
nano 05_genome_assembly.sh
sbatch 05_genome_assembly.sh
```

Batch job submission failed: Invalid account or account/partition combination specified
Now try with "old" project code, the grid, and some thread and core option

```
cp 03_genome_assembly.sh 06_genome_assembly.sh
nano 06_genome_assembly.sh
sbatch 06_genome_assembly.sh
```


## 2022-04-08

Create new folder 02_canu for next try of assembly in case it has problems with duplicate files.

```
cp 06_genome_assembly.sh 07_genome_assembly.sh
nano 07_genome_assembly.sh
sbatch 07_genome_assembly.sh
# try this next setting if file 07 also fails (runs in folder 02_canu)
module load canu/2.0
```
 
Try to solve github problem now.


```
# I am in the folder melina_genomeanalysis_paper1 and want to add the code folder which is one level underneath
# No let's start with just uploading 07_genome_assembly.sh, I am in folder code
git add 07_genome_assembly.sh
git commit -m "latest version batch script to run genome assembly"
git push origin main
```

I followed this link
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token

Preparing the assembly evaluation, once my assembly is done.
In code folder, copy the old script to have a draft to start with.

```
cp 07_genome_assembly.sh 08_assembly_evaluation
nano 08_assembly_evaluation
```

Downloaded reference genome for _Enterococcus faecium_

try to find which module I need to load.

```
module load bioinfo-tools
module spider quast
module load quast
quast -help
```



## 2022-04-19

evaluate the assembly, choose the .contigs.fasta file

```
# in my canu_02 folder
cp Efacium_g_assembly_08-04-2022-try01.contigs.fasta /home/melinam/genome_analysis/melina_genomeanalysis_paper1/code/Efacium_g_assembly_08-04-2022-try01.contigs.fasta 

# in code folder
mv 08_assembly_evaluation 08_assembly_evaluation.sh
sbatch -M snowy 08_assembly_evaluation.sh
```
Then I downloaded the report.pdf file 

Start to prepare genome annotation

```
cp 08_assembly_evaluation.sh 09_genome_annotation.sh
nano 09_genome_annotation.sh
```


## 2022-04-21

run genome annotation
```
sbatch -M snowy 09_genome_annotation.sh

#then look at all the output files with "more"
more g_annotation_21_04_2022_try01.ffn
```

using artemis for visualization, use interactive session, not salloc!!!
also it has to be in mobaxterm, NOT terminal, for artemis to run
```
# no! salloc -A uppmaxxxx -M snowy -p core -n 2 -t 02:00:00 --reservation=xxxx
interactive -A uppmax2022-xxx -t 1:30:00 -c 1 -M snowy 
module load bioinfo-tools
module load artemis
art g_annotation_21_04_2022_try01.gff
```

also check some old files for annotation
copy the histogram .png file
```
less Efacium_g_assembly_08-04-2022-try01.report
```


## 2022-04-26

```
# uploading the contents of the folder codeclean, I am in folder codeclean
git add 07_genome_assembly.sh
git commit -m "latest version batch script to run genome assembly"
git push origin main

git add 08_assembly_evaluation.sh
git commit -m "latest version batch script to run assembly evaluation"
git push origin main
```

## 2022-04-27
Run Blastn between my aligned and annotated genome and the reference genome from NCBI
```
cp 09_genome_annotation.sh 10_synteny_comparison.sh
nano 10_synteny_comparison.sh
interactive -A uppmax2022-xxx -t 1:30:00 -c 1 -M snowy
module load bioinfo-tools
module load blast
# check the blast cookbook and adjust my batch script
# unzip the file in the code folder
gunzip GCF_009734005.1_ASM973400v2_genomic.fna.gz
sbatch -M snowy 10_synteny_comparison.sh
```

Now look at the result in artemis
```
module load artemis
art 10_synteny_blast_27-04-2022.out
```
It has problems opening the file, so I try -outfmt 6 instead of -outfmt 7 in my batchscript, which I call 10_synteny_comparison_02.sh
```
cp 10_synteny_comparison.sh 10_synteny_comparison_02.sh
nano 10_synteny_comparison_02.sh
sbatch -M snowy 10_synteny_comparison_02.sh
```
Then I try again to run artemis again.
Use act instead of art
```
act
# then choose
# 10_synteny_comparison_02.sh for comparison
# GCF_009734005.1_ASM973400v2_genomic.fna as one sequence
# Efacium_g_assembly_08-04-2022-try01.contigs.fasta as the other sequence
```

Now start Reads-Pre-Processinng on the Illumina data with FastQC and Trimmomatic
```
module load bioinfo-tools
module spider fastqc
module load FastQC
module spider trimmomatic
module load trimmomatic
FastQC -help
```
Now prepare the script for FastQC
```
cp 10_synteny_comparison.sh 11_FastQC_bef-trim.sh
nano 11_FastQC_bef-trim.sh
sbatch -M snowy 11_FastQC_bef-trim.sh
```
Then download the two html-files.


## 2022-04-28
Trimmomatic

```
interactive -A uppmax2022-xxx -t 1:30:00 -c 1 -M snowy
module load bioinfo-tools
module load trimmomatic
trimmomatic -help
cp 11_FastQC_bef-trim.sh 12_Trimmomatic.sh
nano 12_Trimmomatic.sh
sbatch -M snowy 12_Trimmomatic.sh
```

Then check quality with FastQC again
```
cp 11_FastQC_bef-trim.sh 13_FastQC_after_trim.sh
nano 13_FastQC_after_trim.sh
sbatch -M snowy 13_FastQC_after_trim.sh
```
Download the four html-files.  

Time for RNA Sequence Alignment.

```
cp 13_FastQC_after_trim.sh 14_bwa.sh
nano 14_bwa.sh
sbatch -M snowy 12_bwa.sh
```



## 2022-05-03

Differential Expression Analysis

```
# first clean up code folder
mkdir slurm_files
mv slurm-6171387.out slurm_files/
# etc ...
cp 14_bwa.sh 15_htseq.sh
nano 15_htseq.sh
sbatch -M snowy 15_htseq.sh
```

## 2022-05-11

writing on R script to analyze output data from htseq by usingDESeq2 in R "DESeq2_analysis.R"


## 2022-05-13

update the github, in codeclean:

```
git pull origin main
# in text editor, type "i"
# write comment message
# ctrl c, ":wq" enter
# then push

git add * 
git commit -m "latest version batch scripts"
git push origin main
```
continue with the other code files  
continue with R script  
search for the function of my top up- and downregulated genes by looking at the annotated genome file
```
less g_annotation_21_04_2022_try01.ffn
```


## 2022-05-16

tnseq

```
cp 14_bwa.sh 17_bwa_tn.sh
nano 17_bwa_tn.sh
sbatch 17_bwa_tn.sh

cp 15_htseq.sh 18_htseq_tn.sh
nano 18_htseq_tn.sh
sbatch 18_htseq_tn.sh
```
plus writing the R script for this analysis as well: 19_DESeq2_Tn.R


## 2022-05-17
keep working on wiki  
continue data interpretation
```
interactive -A uppmax2022-xxx -t 2:30:00 -c 1 -M snowy 
```

