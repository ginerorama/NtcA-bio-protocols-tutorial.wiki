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

macs will generate 4 files including, NtcA_N_peaks.xls file. This is a tabular file which contains information about called peaks. This file can be opened in excel an include information about the peaks detected: chromosome name, start position of peak, end position of peak, length of peak region, peak summit position related to the start position of peak region, number of tags in peak region, -10*log10(pvalue) for the peak region, fold enrichment for this region against random Poisson distribution with local lambda and FDR in percentage. Check in your NtcA_N_peaks.xls that a total of 96 binding peaks were detected. The macs analysis generates another 3 additional files NtcA_N_peaks.bed (BED format file containing the peak locations), NtcA_N_summits.bed (BED format file containing the summits locations for called peaks), and NtcA_N_negative_peaks.xls (A tabular file containing information about negative peaks, in our case 0 negative peaks were called). A detailed explanation about all setting options available for macs can be found at https://github.com/taoliu/MACS/blob/macs_v1/README.rst).

Note: the bed file generated with MACS could it also inspected using IGV after load the Synechocystis genome files present in this tutorial. Although only [file 1](https://github.com/ginerorama/NtcA-bio-protocols-tutorial/blob/master/pcc6803.genome.fasta)(pcc6803.genome.fasta) is loaded directly in IGV, [file 2](https://github.com/ginerorama/NtcA-bio-protocols-tutorial/blob/master/pcc6803.genome.fasta.fai)(pcc6803.genome.fasta.fai) have to be in the same path that file 1.