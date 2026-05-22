### Reads quality control

**1. How is the quality of your data?**

This was my thought process after the first QC on illumina DNA data:

 "Since there is no warnings for adapter sequences or over-represented sequences I am unsure about weather or not we have any adapter sequence contamination for this data, but there is indications that there is some sort of contamination when looking at the per base sequence content and the duplicaiton levels. Based on this, and the fact that we have to run trimming as part of the analyses for this project, I will trim the data and also include the ILLUMINACLIP step just in case there is some adapter sequences. But in general this quality is already good." (based on reading the [FastQC page](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [this post by Michigan state university](https://rtsf.natsci.msu.edu/genomics/technical-documents/fastqc-tutorial-and-faq.aspx) and [this page by CD genomics](https://bioinfo.cd-genomics.com/quality-control-how-do-you-read-your-fastqc-results.html)).

for RNA however, more flags were given. This may, however be normal since some of the metrics that FastQC uses are not transferring well to RNA-seq data. This is further describe below in question 2. 

Overall, the quality of our data was pretty good already to start with :) 


**2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**

There are no fails for the DNA data. In the RNA data however, I get a fail for "per base sequence content" and "sequence duplication levels"

The per base sequence content is due to RNA seq library prep, as described on many forums, e.g. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/4%20Per%20Base%20Sequence%20Content.html. We see that the graph for the RNA data (posted on my wiki [here](https://github.com/aljo6352/project_GA/wiki/1.-Preprocessing#rna-quality-check-results)) matches what would be the expected error due to the bias that occur in the beginning of RNA data. This should not mean that the subsequent analysis will be bad since it is more a fault of the way FastQC is not optimalized for RNA. 

The Sequence duplication levels generate a fail because the software is very sensitive here. If we compare the bad example plot and good example plot from the [FastQC documentation](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) we see that my plot is not as skewed from the good data as the fail tag may indicate. The Fail should be a warning that we may have some sequences that have been overamplified in PCR/biases in amplificaiton. This should however, once again, generate an even more skewed plot than mine so I would say it should not damage the rest of the results. 

### Reads preprocessing

**3. How many reads have been discarded after trimming?**

Trimmomatic results: 

`Input Read Pairs: 20979851 Both Surviving: 20737992 (98.85%) Forward Only Surviving: 147044 (0.70%) Reverse Only Surviving: 88048 (0.42%) Dropped: 6767 (0.03%)`

Trimmomatic outputs both paired and unpaired results, and since we will move forward with the data from the paired files, this means that we will disregard all pairs that were disregarded in either forward or reverse. This means the data to continue with is the 98.85% in "both surviving". We dropped 241859 pairs. 

**4. How can this affect your future analyses and results?**

Can improve since we removed potential contamination of adapter sequences that were not properly trimmed earlier. The removed bases can also be ones with low phred scores and thus hard to interpret since we can't be sure of them being the base we gave it. 

We should not assume that it hurts our analysis to remove some data since using low quality inputs gives bad results in these types of pipelines. 

**5. How is the quality of your data after trimming?**

The quality after trimming is almost identical to before. We get the same warnings. Only noticable difference is a slightly higher per base quality towards the end of the sequences. But as mentioned before, data already looked good enough and we will continue working with this trimmed data for future steps.

After RNA trimming there was also another graph now that gives a warning "sequence length distribution", which did not give a warning before. But I don't think we should worry too much about this since it is almost identical and is a result of that all sequences now are no more than 150bp exactly. 

**6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**

I uses the example run from the trimmomatic manual. These are LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36.

### Genome and Metagenome Assembly

**7. What information can you get from the plots and reports given by the assembler (if you get any)?**

We get a [report](https://github.com/aljo6352/project_GA/blob/main/analyses_outputs/2_assembly/2_01_canu/2_01_canu.report) form canu that shows the distribution of how often a certain number of identical k-mers appears. We can see that when it first tried using 16-mers most k-mers appeared a few to about 20 times. When 22-mers were used we get another "peak" where many k-mers have 20-50 occurences.  
The report tells us that the final assembly is based on the 22mers, and that we have 55 contigs and additionally 51 bubbles, which in further analysis will be treated as a total of 106 contigs. 


**8. What intermediate steps generate informative output about the assembly?**

BUSCO and QUAST. 

We can see in the BUSCO reports when we compare before and after polishing with pilon that there is some differences, not huge ones but at least we see improvments have been made. 

For instance we see that the completeness score has went up slightly, from 9.4% to 9.5%, complete BUSCOS has increased from 151 to 154. 
Total length changed from 2136XXXX bp 2153XXXX bp. 
Scaffold N50 = contig N50 which was 916Kb before polishing and 922 kb after polishing. Since the number of contigs have not changed, this is most likley a reflection of the increased total length of the assembly. This can happen since one of the things pilon does with the short read data is filling in gaps. 

for QUAST we get more information about the NX values and the lenght distribution of the contigs, i.e. this plot: 
<img width="800" height="400" alt="Screenshot 2026-05-19 204539" src="https://github.com/user-attachments/assets/de2d38c0-61c8-471f-a81e-4d044a847407" />


**9. How many contigs do you expect? How many do you obtain?**

Optimally we would like one contig for the whole chromosome, but I would not say we can realistically expect that. I obtained 106 contigs. 

**10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?**

YES. They use different algorithms that have effects on outcome. Choosing the right assembly algorithm is a key step in designing an assembler, and poses questions such as what type of overlap graph to choose, how the k-mer size is chosen (even though this can be user-defined), and how decisions on unclear regions (e.g. repeats) are made. 

**11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**

22mers were used by canu. Smaller k-mer sizes means more overlaps and thus more data to traverse in the assembly graph and choosing the right formation for assembly. It also leads to less computational effort due to more overlaps and more identical k-mers. But small k-mer sizes may mean loss of short repeats such as "ATATAT" in a sequence. Larger k-mer sizes also means fewer solutions to an assembly graph (which in our case with canu, based on celera assembler, is an overlap graph). 

**12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

Trying to remove errors, especially important with long-read data that has high error rates. This happens either through alignment to reference genome (can be inputted in the assembly call for assemblers that do this step), or self-alignment where reads are aligned to each other which would function due to using high coverage reads when assembling. 

### Assembly evaluation

**13. How does your assembly compare with the reference assembly? What could have caused the differences?**

The reference from the article by Zhou *et al.* (2019) is for the whole genome so of course the two are not directly comparable. E.g. they had a BUSCO score of 97% in the article because they had 14 chromosomes, instead of 1.

**14. Do you think your assembly is better/worse than the public one?**
 
My assembly is worse not only because it is not complete, but also due to time and experience invested to the assembly. They also performed some steps that i did not do, such as contamination control against BLAST and three total rounds of SNP and indel correction with pilon. 

### Annotation

**15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

BRAKER detects transcripts, coding sequences, introns, exons, start/stop-codons and mRNA, as outputted in the braker.gtf file. 

None of these features is 100% trustworthy due to the nature of eukaryotic protein processing. The program looks for typical patterns of these features, such as low complexity regions, short repeats, known promotors and binding sites for RNA polymerase. Combined with RNA-seq data. The RNA data can help build confidence in where a start and stop codon is, and the overall positions of genes (except for the genes which are not expressed at the time of the RNA sequencing). The transcripts are maybe less trustworthy, since we don´t know if there will be more processing before they become a mature protein, and presumably we want to know the transcripts to be able to infer protein function. 

**16. How can you evaluate the quality of the obtained functional annotation?**

We can compare it with the structural annotation and see how many were not included in the functional annotation file.

**17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

There is a total of 125358 features annotated in the braker.gtf file, and they are:

| feature | occurances |
| -------- | --------- |
| genes     | 3269     |
| transcripts | 5722 |
| CDS | 35926 |
| exons | 35926 |
| introns | 30228 | 
| mRNA | 2879 |
| start_codon | 5699 |
| stop_codon |  5709 | 

All these values were extracted by using Rstudio, after loading the braker.gtf file and adding a header where the feature type was in column "what", i ran
braker_FEATURE <- brakergtf[grepl('feature', brakergtf$what),] 
and looked at the size of the braker_FEATURE variable, for each feature. 

**18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

I think these are the around 2000 genes that are predicted by BRAKER (total 3269 genes predicted) but not annotated by eggnog (total 1146 annotated predicted genes) since the eggnog documentation says the following:
"Entirely uninformative annotations (based on a list including such descriptions as "no annotation available" or "hypothetical protein") are discarded." (http://eggnog5.embl.de/#/app/methods ). 

However, this says the discrepancy also could reflect that there is no annotation for this sequence. This could be due to the nature of eukaryotic protein processing in the cell. The BRAKER software looks for patterns of what is a coding region but cannot know how it would be spliced and further processed before being a mature protein. The GO annotations for proteins are based on the mature protein. For the situation which there is a match but it is for a "hypothetical protein", this is because there is a lack of experimental evidence for this protein and its function, but based on patterns of what makes a seuqence a protein-coding one, this sequence has been predicted to be a protein before and now has a high enough sequence similarity to the one found in my assembly. 

This problem is a reflection of how we need more experimental evidence. I think the best way to tackle it is either being very careful with interpreting these functions in e.g. differential expression analysis, or doing what eggnog does, which is remove them from the data. So it depends a bit on what you are using the annotation files for. Either way it is still good practice to keep track of which regions that are structurally predicted to be proteins, but lack a proven function. 
 
### Mapping

**19. What percentage of your reads map back to your contigs? Why do you think that is?**

Not many due to just one chormosome for contig assembly. 9-10 % of RNA reads for each sample were mapped.

**20. What do you interpret from your read coverage differences across the genome?**

Some of the contigs have relativley extreme coverage differences, such as in this region: 
<img width="700" height="221" alt="Screenshot 2026-05-22 024232" src="https://github.com/user-attachments/assets/393290b9-1483-46c9-a3d3-aa5c18219128" />

Which I don't find too wierd since a lot of eukaryotic genomes, and especially plants, are non-coding regions. There is of course going to be large segments with no mapped reads. There is also going to be more reads in an area within the coding region, even though the coverage is going to not go from 0 to very high in a few bases, due to the mapped reads being differently processed at the time of the RNAseq. 

**21. Do you see big differences between replicates?**

Based on looking through a lot of the contigs in IGV between control and treated, and then between the different controls, I would not say that there is a huge difference between the replicates. Small differences occur but alot of it is very similar. There are, however, some exeptions, such as this region (here shown between two controls): 

<img width="700" height="400" alt="igv_snapshot_1" src="https://github.com/user-attachments/assets/319f4ffb-3457-4b46-b8ef-35b2e30e880c" />

Note, however, that these regions that are very contrasting between replicates may be explained by incorrect mapping, since this is a region with reads with a map quality score of 1 or 0, and it is not even mapped to a location that braker annotated as a gene. 
 
### Read counting

**22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?**

<img width="600" height="400" alt="4_02_countspergene" src="https://github.com/user-attachments/assets/4fa7e44b-ee5f-48b8-91f5-359637cfca64" />

If a gene is expressed is relative, e.g. between control and treated samples. But what we do see is that many genes are actually not expressed at all with a count of 0, this is true for 1200-1400 genes per sample. 

`sample | genes with 0 counts`

`control1    1358 `

`treated1    1224 `

`control2    1304 `

`treated2    1394 `

`control3    1270 `

`treated3    1273`

### Expression analyses

**23. If your expression results differ from those in the published article, why could it be?**

The amount of differently expressed genes (in percentage) is drastically different as described in my [differential expression results](https://github.com/aljo6352/project_GA/wiki/4.-Differential-Expression#number-of-up--and-downregulated-genes). This could be due to lacking annotations found by BRAKER or because the frequencies of heat-stress response genes is lower on chromosome 3 than the whole genome. 

**24. How do the different samples and replicates cluster together?**

<img width="500" height="300" alt="4_03_PCAplot" src="https://github.com/user-attachments/assets/26749cbe-0194-405f-8dba-05eccf15d807" />

We see that the biggest separation in our data set is found between control and treatment groups, as seen in the first principal component that captures 59% of the variation. There is also a lot of separation in PC2 between one of the control samples, but I still would say that this plots tells us that the differential expression analysis will mostly capture the genes that separates the two treatments.

**25. How did you sort your differential expression results? Why?**

adjusted p-value threshold: 0.05 log2fold threshold: 2. This value was decided upon based on my background knowledge, some common values found in other analyses online, with some guidance from [this](https://biostatsquid.com/choose-thresholds-for-dge-analysis/) post. It seems like most DE analyses uses a log2fold threshold of 0.5 - 2, representing about 1.5 to 4-fold increase in the treated group. Since we only had three replicates and are not too worried about missing some genes that may or may not differ too much, I decided that the more stringent threshold was the way to go. I also tried some different thresholds and saw how this looked in the volcano plot and saw no indication that the lower log2FC values would make more natural splits in the data.

**26. Do you need a normalization step? What would you normalize against? Does DESeq do it?**

No, DEseq assumes the data has not been normalized. This is because we cannot normalize against total reads since we may have more reads from one sample than another. If we were to compare wihtin-sample expression we could normalize. Otherwise the Deseq2 library uses relative log expression, which is a method to scale the counts in reference to how large the samples total data is. 

**27. What would you do to increase the statistical power of your expression analysis?**

Adding more replicates is the main thing here. Potentially we could also lower pvalue but without more replicates this will lead to very few genes to compare if a further analysis such as enrichment analysis was performed. 
