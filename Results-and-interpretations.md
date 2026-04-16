

"A section for each analysis you run (quality control, assembly, RNA mapping, etc.) with explanations on methods you are using, the results you got, a short discussion about them, etc.")

# 1. Preprocessing
## 1.00 FastQC 
These steps were performed with FastQC v. 0.12.1 by running the scripts found [here](https://github.com/aljo6352/project_GA/tree/main/code/1_preprocessing) with the command-line prompt "sbatch [script_name]"

### DNA quality check. 
#### Illumina reads
the results can be found in the output folder under [1_preprocessing/1_00_fastQC_DNA](https://github.com/aljo6352/project_GA/tree/main/analyses_outputs/1_preprocessing/1_00_fastQC_DNA). 
We find that we have warnings for 
- per base sequence content
<img width="550" height="300" alt="Screenshot" src="https://github.com/user-attachments/assets/eff7f2df-2e1b-4e01-b54d-9ae64be33c17" />

- sequence length distribution
<img width="550" height="300" alt="Screenshot 2026-04-12 184840" src="https://github.com/user-attachments/assets/de747495-a615-4ca0-8ad6-74c7cc017151" />

- sequence duplication levels
<img width="550" height="300" alt="Screenshot 2026-04-12 185001" src="https://github.com/user-attachments/assets/2a2a717c-2edd-4193-984b-f081af157646" />

and the rest of the statistics are good. (Images are for the R2 data but looks identical for R1.)

I did some research into how to interpret these warnings and all the plots, e.g. in the [FASTQC page](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), and some other sources (such as [this post by Michigan state university](https://rtsf.natsci.msu.edu/genomics/technical-documents/fastqc-tutorial-and-faq.aspx) and [this page by CD genomics](https://bioinfo.cd-genomics.com/quality-control-how-do-you-read-your-fastqc-results.html)). 

Since there is no warnings for adapter sequences or over-represented sequences I am unsure about weather or not we have any adapter sequence contamination for this data, but there is indications that there is some sort of contamination when looking at the per base sequence content and the duplicaiton levels. Based on this, and the fact that we have to run trimming as part of the analyses for this project, I will trim the data and also include the ILLUMINACLIP step just in case there is some adapter sequences. But in general this quality is already good. 

#### nanopore reads

### RNA quality check 

Results can be found [here](https://github.com/aljo6352/project_GA/tree/main/analyses_outputs/1_preprocessing/1_00_fastQC_RNA) and we see some common patterns from RNA data. We get fails for 
- per base sequence content (image below is from treated, replicate 2, reverse read, but looks almost identical for all data)
<img width="550" height="300" alt="Screenshot 2026-04-12 212740" src="https://github.com/user-attachments/assets/aeb5672a-d213-46e8-a50e-6499cb83fe05" />

- sequence duplication levels
<img width="550" height="300" alt="Screenshot 2026-04-12 212942" src="https://github.com/user-attachments/assets/aebec4cb-5f5e-4ba2-9897-ef9f63f68e47" />

This indicates that we potentially need to trim. However some of the fails are expected due to this being RNA data, so if it still is not "perfect" after trimming we don't have to worry too much.  

We also get warnings for 
- per sequence GC content (even though after looking at the graph I would not consider this something to worry too much about)
- per tile sequence quality (only for all the forward reads and not for any reverse)

## 1.1 Trimming

### Trimming Illumina DNA data

As mentioned in 1.0, we will do the ILLUMINACLIP step first.  For the adater seq, I see from the Methods section in the article by Zhou _et al._ (2023) that they used PCR-free Truseq library for adapters when generating both DNA and RNA data. We see in the [trimmomatic manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) that we should use either "TruSeq2-PE.fa" or "TruSeq3-PE.fa". Since the data is relatively new it seems like the Truseq3 adapter is most likely what was used. The parameters will be the ones given in the example in the manual, which are 2:30:10. 

As for the rest of the steps, I will use the example run, once again, from the trimmomatic manual. These are LEADING:3
TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36. 

### Trimming RNA data
Here we will use the same parameters as for DNA data: ILLUMINACLIP with TruSeq2-PE.fa, LEADING:3
TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

## 1.2 FastQC after trimming

### DNA illumina

The quality after trimming is almost identical to before. We get the same warnings. Only noticable difference is a slightly higher per base quality towards the end of the sequences. But as mentioned before, data already looked good enough and we will continue working with this trimmed data for future steps. 

### RNA 

After trimming it does not seem like any large improvements were made, as susprected, here either. The results are almost identical to before trimming, but we also have another graph now that gives a warning "sequence length dirstribution"

before trimming vs after trimming:

<img width="400" height="200" alt="Screenshot 2026-04-15 172618" src="https://github.com/user-attachments/assets/56bcdfd5-a34a-4b0c-8faa-20d446f3aa42" /> <img width="400" height="200" alt="Screenshot 2026-04-15 172646" src="https://github.com/user-attachments/assets/7aa2c7a2-cfc4-4ac5-b435-3eec0226cd35" />

But I dont think we should worry too much about this. My only question is if we used the wrong parameters for trimmomatic and it trimmed things we should have kept to have better sequence length distribution? since now it says, in base statistics, seq. length 36-150bp and before trimming it just said 150bp.

# 2. Assembly of chromosome 3

## 2.1 Assembly from nanopore data with Canu

Based on the results of other students we use 16m as expected genome size for chromosome 3 when running canu. 


## 2.2 alignment of illumina to contigs with BWA

First we generated the index file with the BWA index command. this required to choose between is and bwtsw option, based on the size of input file. Our input file is XXXX so we use XXX. 

Afterwards we have to choose the BWA algorithm. Reading the [tutorial](https://bio-bwa.sourceforge.net/bwa.shtml) I judge that the mem method is the best since its recommended and newer. 





