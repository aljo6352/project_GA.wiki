## Overview
This project is inspired by the article "Chromosome-level genome assembly of *Niphotrichum japonicum* provides new  insights into heat stress  responses in mosses" by Zhou *et al.* from 2019. In the article they both 
1) assembled the genome of the brophyte *N. japonicum*, and
2) did a transcriptome analysis at different time points during heat treatment.

As a result they proposed some genes important for heat stress in the species, their organization and potential origin.

I will use the data obtained by Zhou *et al.*, which is both short- and long-read data from *N. japonicum* and try to replicate parts of their results. Due to time constraints I will, however, just focus on chromosome 3 of the genome.

### Goals and Hypothesis

The main goal is to re-assemble chromosome 3 of *N. japonicum* and perform a differential expression analysis based on the time-points during the heat treatment performed by Zhou *et al.* (2019). If there is time, I would like to also analyze which functions these genes have in terms of GO tags. Also i want to perform a syntety comparison with the genome of *Ceratodon purpureus*. 

Since I'll be using the exact same data it is reasonable to assume my results will at least somewhat overlap with the results presented in the article. 

**[add expected length of chr 3, genes found by DE, other general patterns, what may be missed due to just chr. 3, etc.]**


### Results and discussion
-Any general thoughts, discussions, speculation, etc. that you may have about the project and your overall results

- more upregulated genes than downreg.
- IVG snapshot of g108 and discussion + maybe more genes ?
- GO terms for some upregulated genes. 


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

