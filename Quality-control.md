## Quality control analysis of the sequencing reads using FastQC. 

Before analysing your sequences, you should always to perform some simple quality controls to ensure that the raw data looks correctly. FastQC contains different analysis modules (For further details and some of the most important quality reports include the Per base sequencing quality (the higher the score the better the base call, in any case the lower quartile for any base should be lower than 10), Per base sequence content (Should show non-random distribution of the nucleotide at each base; difference between A and T, or G and C should not be greater than 10% in any position) and Duplicate sequences (non-unique sequences amount should not be higher than 20% of the total sequences).Further information about all FastQC modules can be found at https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/

Note: Although FastQC could be running using command line execution it also has a graphical user interface that facilitate the analysis for researcher not familiarized with command line programs.


