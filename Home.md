## Overview
This project is inspired by the article "Chromosome-level genome assembly of *Niphotrichum japonicum* provides new  insights into heat stress  responses in mosses" by Zhou *et al.* from 2019. In the article they both 
1) assembled the genome of the brophyte *N. japonicum*, and
2) did a transcriptome analysis at different time points during heat treatment.

As a result they proposed some genes important for heat stress in the species, their organization and potential origin.

I will use the data obtained by Zhou *et al.*, which is both short- and long-read data from *N. japonicum* and try to replicate parts of their results. Due to time constraints I will, however, just focus on chromosome 3 of the genome.

### Goals and Hypothesis

The main goal is to re-assemble chromosome 3 of *N. japonicum* and perform a differential expression analysis based on the time-points during the heat treatment performed by Zhou *et al.* (2019). If there is time, I would like to also analyze which functions these genes have in terms of GO tags. Also i want to perform a syntety comparison with the genome of *Ceratodon purpureus*. 

Since I'll be using the exact same data it is reasonable to assume my results will at least somewhat overlap with the results presented in the article. 

In the article the found that 37% of the total gene set was differently expressed between control and treatment. This is for the whole genome and may vary alot between chromosomes, but I would at least expect a decently large amount of genes to be differently expressed. However, this percentage can also be affected by poor annotation and depend on thresholds for differently expressed genes. 

### Results and discussion

Most results and their interpretations are in respective pages for their analysis, this is just a general overview. 

#### Assembly and annotation of chromosome 3

In my analysis I managed to assemble chromosome 3 of the *N. japonicum* genome into 106 contigs. The quality of the assembly is hard to decide due to only one chromosome being there, but from the clues that we have 106 contigs of which 51 are bubbels means that we are very far from the goal of a single whole assembled chromosome. 

The chromosome was annotated to have 3269 genes based on structural annotation but only 1146 of these matched sequences with a described function. 

#### Differential expression during heat stress

We see that 254 genes are differently expressed between treatment and sample at a significance of padj<0.05 and log2Foldchange > 2. If we look at the volcano plot we also  see that there are more strongly upregulated genes in the treatment than strongly downreugulated. This could be interpreted as that *N. japonicum* has genes that are specifically good for heat stress. The over-representation of genes on the upregulation indicates that activating these are a response to heat and maybe these genes are of interest for understanding heat resistance in plants.

<img width="500" height="300" alt="4_03_volcanoplot" src="https://github.com/user-attachments/assets/3950d047-6281-484a-952a-cb6a92174e85" />

We also note that only 254 out of the 3269 (predicted) genes in our samples are differently expressed, which is a drastic difference between the 37% value from the article. 

I also looked into the function of two of the differentially expressed genes, which is discussed at the end of the [differential expression page](https://github.com/aljo6352/project_GA/wiki/4.-Differential-Expression)

## Wiki structure

The general overview and plan of the project is presented in the [project plan wiki page](https://github.com/aljo6352/project_GA/wiki/Project-plan). 

The methods (software versions & explanations about input parameters, where applicable), results and interpretations (where applicable) are presented in the wiki pages for each general phase, which are:
- [1. Preprocessing](https://github.com/aljo6352/project_GA/wiki/1.-Preprocessing) 
- [2. Assembly of chromosome 3](https://github.com/aljo6352/project_GA/wiki/2.-Assembly-and-annotation-of-chromosome-3)
- [3. Annotation](https://github.com/aljo6352/project_GA/wiki/3.-Annotation)
- [4. Differential expression](https://github.com/aljo6352/project_GA/wiki/4.-Differential-Expression)
- [5. Extra analysis.](https://github.com/aljo6352/project_GA/wiki/5.-Extra-analyses)

Code for each step is found in this repository following the same structure and numbering as in this wiki.

There is also a [weekly log](https://github.com/aljo6352/project_GA/wiki/weekly-log) page to follow my working process over the weeks. 

## References
Zhou X, Peng T, Zeng Y, Cai Y, Zuo Q, Zhang L, Dong S, Liu Y. 2023. Chromosome-level genome assembly of *Niphotrichum japonicum* provides new insights into heat stress responses in mosses. Frontiers in Plant Science. [doi 10.3389/fpls.2023.1271357.](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1271357/full)

