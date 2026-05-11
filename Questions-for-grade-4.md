**Reads quality control**

*1. How is the quality of your data?*

This was my thought process after the first QC on illumina DNA data:

 "Since there is no warnings for adapter sequences or over-represented sequences I am unsure about weather or not we have any adapter sequence contamination for this data, but there is indications that there is some sort of contamination when looking at the per base sequence content and the duplicaiton levels. Based on this, and the fact that we have to run trimming as part of the analyses for this project, I will trim the data and also include the ILLUMINACLIP step just in case there is some adapter sequences. But in general this quality is already good." (based on reading the [FastQC page](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [this post by Michigan state university](https://rtsf.natsci.msu.edu/genomics/technical-documents/fastqc-tutorial-and-faq.aspx) and [this page by CD genomics](https://bioinfo.cd-genomics.com/quality-control-how-do-you-read-your-fastqc-results.html)).

for RNA however, more flags were given. This may, however be normal since some of the metrics that FastQC uses are not transferring well to RNA-seq data. This is further describe below in question 2. 

Overall, the quality of our data was pretty good already to start with :) 


*2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?*

--

!!**RNA data e.g. trimming. Discuss a little more and add to wiki.**

**Reads preprocessing**

*3. How many reads have been discarded after trimming?*

Trimmomatic results: 

`Input Read Pairs: 20979851 Both Surviving: 20737992 (98.85%) Forward Only Surviving: 147044 (0.70%) Reverse Only Surviving: 88048 (0.42%) Dropped: 6767 (0.03%)`

Trimmomatic outputs both paired and unpaired results, and since we will move forward with the data from the paired files, this means that we will disregard all pairs that were disregarded in either forward or reverse. This means the data to continue with is the 98.85% in "both surviving". We dropped 241859 pairs. 

*4. How can this affect your future analyses and results?*

Can improve since we removed potential contamination of adapter sequences that were not properly trimmed earlier. The removed bases can also be ones with low phred scores and thus hard to interpret since we can't be sure of them being the base we gave it. 

We should not assume that it hurts our analysis to remove some data since using low quality inputs gives bad results in these types of pipelines. 

*5. How is the quality of your data after trimming?*

The quality after trimming is almost identical to before. We get the same warnings. Only noticable difference is a slightly higher per base quality towards the end of the sequences. But as mentioned before, data already looked good enough and we will continue working with this trimmed data for future steps.

After RNA trimming there was also another graph now that gives a warning "sequence length distribution", which did not give a warning before. But I don't think we should worry too much about this since it is almost identical and is a result of that all sequences now are no more than 150bp exactly. 

*6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?*

I uses the example run from the trimmomatic manual. These are LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36.

**Genome and Metagenome Assembly**

*7. What information can you get from the plots and reports given by the assembler (if you get any)?*

Canu: 



*8. What intermediate steps generate informative output about the assembly?*

fastQC and QUAST. talk about the differences were very small

*9. How many contigs do you expect? How many do you obtain?*

55 from canu, after pilon tho? look up. 

*10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?*

YES. They use different algorithms that have effects on outcome. 

*11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?*



*12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?*



**Assembly evaluation**

*13. How does your assembly compare with the reference assembly? What could have caused the differences?*

*14. Do you think your assembly is better/worse than the public one?*
 
**Annotation**

*15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?*

*16. How can you evaluate the quality of the obtained functional annotation?*

*17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?*

*18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?*
 
**Mapping**

*19. What percentage of your reads map back to your contigs? Why do you think that is?*

Not many due to just one chormosome for contig assembly

*20. What do you interpret from your read coverage differences across the genome?*

*21. Do you see big differences between replicates?*
 
**Read counting**

*22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?*
 
**Expression analyses**

*23. If your expression results differ from those in the published article, why could it be?*

*24. How do the different samples and replicates cluster together?*

*25. How did you sort your differential expression results? Why?*

*26. Do you need a normalization step? What would you normalize against? Does DESeq do it?*

*27. What would you do to increase the statistical power of your expression analysis?*
