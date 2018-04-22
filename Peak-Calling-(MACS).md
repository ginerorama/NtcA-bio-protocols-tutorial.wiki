# Peak Calling analysis with MACS.

Peak calling is performed using two programs, the Model-Based Analysis for ChIP-Seq (MACS) and the Bioconductor R package BayesPeak. Both programs could work without Input files using regional counts from IP as background. When Input is available, they will compare IP with input to identify enrichment allowing a better sensitivity and specificity than IP alone. For both programs the previously generated BAM files from IP and Input libraries were used as inputs files. MACS is a very popular peak finder program that can be run using a command line interface in Linux or MAC computer. Here we will only show a standard analysis with MACS using command line, in the case you are interesting to use BayesPeak please see the original vignette available at the Bioconductor [webpage](https://bioconductor.org/packages/release/bioc/html/BayesPeak.html).

### An example of peak calling using macs:  

>`:$ macs14 –t ChIP_alignment_file.bam -c Input_alignment_file.bam  -g genome_size -n outputfile_name --bw 
--nomodel --shiftsize`

### Arguments: 
* `–t ChIP_alignment_file.bam:` ChIP-seq treatment BAM file
* `-c Input_alignment_file.bam:` The control or input BAM file 
* `-g genome_size:` genome size of your sequenced organism
* `-n outputfile_name:` The name of any of the macs files generated during the analysis`
* `--bw:` band width, which is used to scan the genome for model building. This parameter can be set as the sonication fragment size expected (Section B.4 of Procedure)
* `--nomodel:` This setting is optional. Skip the model building step. This is recommended when applying MACS to 
ChIP-seq data with broad peaks.
* `--shiftsize:` The shift size in bp.
 

### Command line to analyze with macs the NtcA ChIP-seq data:

>`:$ macs14 –t N_ChIP_sorted.bam -c N_Input_sorted.bam  -g 3.5e6 -n NtcA_N  --bw 200 --nomodel --shiftsize 50`

output:

`# ARGUMENTS LIST:`    
`# name = NtcA_N `   
`# format = AUTO`      
`# ChIP-seq file = N_ChIP_sorted.bam`    
`# control file = N_Input_sorted.bam`    
`# effective genome size = 3.50e+06`    
`# band width = 200`    
`# model fold = 10,30`    
`# pvalue cutoff = 1.00e-05`    
`# Small dataset will be scaled towards larger dataset.`    
`# Range for calculating regional lambda is: 1000 bps and 10000 bps`    
 
`INFO  @ Sun, 22 Apr 2018 20:14:18: #1 read tag files...`   
`INFO  @ Sun, 22 Apr 2018 20:14:18: #1 read treatment tags...`  
`INFO  @ Sun, 22 Apr 2018 20:14:18: Detected format is: BAM `  
`INFO  @ Sun, 22 Apr 2018 20:14:18: tag size: 51`   
`INFO  @ Sun, 22 Apr 2018 20:14:22: #1.2 read input tags... `  
`INFO  @ Sun, 22 Apr 2018 20:14:22: Detected format is: BAM  `  
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1 tag size is determined as 51 bps`   
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1 tag size = 51`   
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1  total tags in treatment: 282927`   
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1 calculate max duplicate tags in single position based on binomal`   `distribution... `  
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1  max_dup_tags based on binomal = 3 `  
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1 filter out redundant tags at the same location and the same strand by`   `allowing at most 3 tag(s) `  
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1  tags after filtering in treatment: 282668`   
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1  Redundant rate of treatment: 0.00 `   
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1  total tags in control: 340230 `  
`INFO  @ Sun, 22 Apr 2018 20:14:26: #1  for control, calculate max duplicate tags in single position based on`   `binomal distribution... `   
`INFO  @ Sun, 22 Apr 2018 20:14:27: #1  max_dup_tags based on binomal = 3 `   
`INFO  @ Sun, 22 Apr 2018 20:14:27: #1 filter out redundant tags at the same location and the same strand by`   `allowing at most 3 tag(s)`   
`INFO  @ Sun, 22 Apr 2018 20:14:27: #1  tags after filtering in control: 340228 `  
`INFO  @ Sun, 22 Apr 2018 20:14:27: #1  Redundant rate of control: 0.00`    
`INFO  @ Sun, 22 Apr 2018 20:14:27: #1 finished! `  
`INFO  @ Sun, 22 Apr 2018 20:14:27: #2 Build Peak Model...`   
`INFO  @ Sun, 22 Apr 2018 20:14:27: #2 Skipped...`    
`INFO  @ Sun, 22 Apr 2018 20:14:27: #2 Use 50 as shiftsize, 100 as fragment length `  
`INFO  @ Sun, 22 Apr 2018 20:14:27: #3 Call peaks... `  
`INFO  @ Sun, 22 Apr 2018 20:14:27: #3 shift treatment data `  
`INFO  @ Sun, 22 Apr 2018 20:14:27: #3 merge +/- strand of treatment data `   
`INFO  @ Sun, 22 Apr 2018 20:14:27: #3 call peak candidates `   
`INFO  @ Sun, 22 Apr 2018 20:14:27: #3 shift control data `  
`INFO  @ Sun, 22 Apr 2018 20:14:27: #3 merge +/- strand of control data`   
`INFO  @ Sun, 22 Apr 2018 20:14:27: #3 call negative peak candidates `   
`INFO  @ Sun, 22 Apr 2018 20:14:28: #3 use control data to filter peak candidates... `   
`INFO  @ Sun, 22 Apr 2018 20:14:28: #3 Finally, 96 peaks are called! `  
`INFO  @ Sun, 22 Apr 2018 20:14:28: #3 find negative peaks by swapping treat and control`   
`INFO  @ Sun, 22 Apr 2018 20:14:28: #3 Finally, 0 peaks are called! `  
`INFO  @ Sun, 22 Apr 2018 20:14:28: #4 Write output xls file... NtcA_N_peaks.xls `  
`INFO  @ Sun, 22 Apr 2018 20:14:28: #4 Write peak bed file... NtcA_N_peaks.bed `   
`INFO  @ Sun, 22 Apr 2018 20:14:28: #4 Write summits bed file... NtcA_N_summits.bed `  
`INFO  @ Sun, 22 Apr 2018 20:14:28: #4 Write output xls file for negative peaks... NtcA_N_negative_peaks.xls `  
`INFO  @ Sun, 22 Apr 2018 20:14:28: #5 Done! Check the output files! `   








macs found 96 peaks and generated 4 files including, NtcA_N_peaks.xls file. This is a tabular file which contains information about called peaks. This file can be opened in excel an include information about the peaks detected: chromosome name, start position of peak, end position of peak, length of peak region, peak summit position related to the start position of peak region, number of tags in peak region, -10*log10(pvalue) for the peak region, fold enrichment for this region against random Poisson distribution with local lambda and FDR in percentage. The macs analysis generates another 3 additional files NtcA_N_peaks.bed (BED format file containing the peak locations), NtcA_N_summits.bed (BED format file containing the summits locations for called peaks), and NtcA_N_negative_peaks.xls (A tabular file containing information about negative peaks, in our case 0 negative peaks were called). A detailed explanation about all setting options available for macs can be found at https://github.com/taoliu/MACS/blob/macs_v1/README.rst).

Note: the bed file generated with MACS could it also inspected using IGV after load the Synechocystis genome files present in this tutorial. Although only [file 1](https://github.com/ginerorama/NtcA-bio-protocols-tutorial/blob/master/pcc6803.genome.fasta)(pcc6803.genome.fasta) is loaded directly in IGV, [file 2](https://github.com/ginerorama/NtcA-bio-protocols-tutorial/blob/master/pcc6803.genome.fasta.fai)(pcc6803.genome.fasta.fai) have to be in the same path that file 1.