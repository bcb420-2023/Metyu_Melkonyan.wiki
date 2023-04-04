
# Part 1: Differential Gene Expression Analysis
## Objectives 
* Assessing to what extent the EMT genes are differentially expressed within the dataset
* Visualize the treatment type clustering among EV (empty vector) vs GLI2
* Applying correction to calculate the expression fold difference between the control and the GLI2 vector containing cells
* Justifying SPP1 differential expression compared to other genes in the dataset

* GLI2: It is a transcription factor that is closely associated with basal sub-type switching in Pancreatic ductal adenocarcinoma (PDAC) of pancreas cells <br>
* EV: Empty vector containing basal cells 
----
## Duration 
Time estimated: ~5 hours <br>
Time took: ~8 hours 
<br> Date started: 2023-03-10 ; Completed: 2023-03-12
## Conclusion
* The differential analysis of gene expression was conducted with the model created
* P-value distribution allowed to strengthen the main conclusion of the paper
* Both upregulated and downregulated genes were found along with strengthening the hypothesis of the main research RNA-seq analysis

# Part 2:  Preliminary ORA
## Objectives
* Creating a model to analyze normalization values from the data
* Assess fold expression difference among the normalized gene expression values
* New GSE131222 data retrieval from Gene Expression Omnibus (GEO)
* Observe the downregulation and upregulation of the GLI2 vector
* Analyze both upregulated and downregulated results

## Duration
Time estimated: ~4 hours <br>
Time took: ~8 hours
<br> Date started: 2023-03-12 
Completed: Around the same time as the assignment's due date. 

## Conclusion
* The fold change after Dox treatment is always almost higher than the empty vector (EV)
* Upregulated genes passing the p-value of 0.0005 is 2434. The stringent p-value allowed a better assess the author's conclusion of EMT genes
* The pathway analysis results allowed me to verify the main hypothesis of the research paper
* The Oncogenes (EMT) were detected
* The upregualted genesa re found to be around 1000 genes whereas the downregulated genes are found to be around 700

## Interpretation

The non-EMT vs EMT genes were detected, they will be later compared to the non-thresholded analysis results. P-value assessments resulted and gave me stringent values. I was able make my analysis more stringent, but  I wanted to stick with my assignment to  make it more dependable.
The Fuurther analysis will show if the authors' hypothesis is correct. I found their hypothesis to be correct and dependable as most of the upregualted gene pathways are related to apoptosis and canerous gene activity. As opposed to downregualted gene pathways are neutral and harmless cellualr activity related.


## Notes
I have had technical difficulties. I have reported these to my TA. The technical difficulty was due to my low RAM usage as well as my program has crashed a couple of times. I suspect the g:Profile packgae has high RAM usage

# References
1) Adams, Christina R, Htet Htwe Htwe, Timothy Marsh, Aprilgate L Wang, Megan L Montoya, Lakshmipriya Subbaraj, Aaron D Tward, Nabeel Bardeesy, and Rushika M Perera. 2019. “Transcriptional Control of Subtype Switching Ensures Adaptation and Growth of Pancreatic Cancer.” Elife 8: e45313.
2) Allaire, JJ, Yihui Xie, Jonathan McPherson, Javier Luraschi, Kevin Ushey, Aron Atkins, Hadley Wickham, Joe Cheng, Winston Chang, and Richard Iannone. 2021. rmarkdown: Dynamic Documents for R. https://github.com/rstudio/rmarkdown.
3) Davis, S., and P. Meltzer. 2007. “GEOquery: A Bridge Between the Gene Expression Omnibus (GEO) and BioConductor.” Bioinformatics 14: 1846–47.
4) Durinck, S., P. Spellman, E. Birney, and W. Huber. 2009. “Mapping Identifiers for the Integration of Genomic Datasets with the r/Bioconductor Package biomaRt.” Nature Protocols 4: 1184–91.
5) Gu, Zuguang. 2022. “Complex Heatmap Visualization.” iMeta 1 (3): e43.
6) Gu, Zuguang, Lei Gu, Roland Eils, Matthias Schlesner, and Benedikt Brors. 2014. “Circlize Implements and Enhances Circular Visualization in r.” Bioinformatics 30 (19): 2811–12.
7) Magliano, Marina Pasca di, Shigeki Sekine, Alexandre Ermilov, Jenny Ferris, Andrzej A Dlugosz, and Matthias Hebrok. 2006. “Hedgehog/Ras Interactions Regulate Early Stages of Pancreatic Cancer.” Genes & Development 20 (22): 3161–73.
8) R Core Team. 2022. R: A Language and Environment for Statistical Computing. Vienna, Austria: R Foundation for Statistical Computing. https://www.r-project.org/.
9) Ritchie, Matthew E, Belinda Phipson, DI Wu, Yifang Hu, Charity W Law, Wei Shi, and Gordon K Smyth. 2015. “Limma Powers Differential Expression Analyses for RNA-Sequencing and Microarray Studies.” Nucleic Acids Research 43 (7): e47–47.
10) Robinson, M. D., McCarthy DJ, and G. K. Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26: 139–40.