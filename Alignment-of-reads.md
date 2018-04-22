## Alignment of the reads to the genome. 

For each sample, mapping the fastq files containing the sequence reads to the reference genome (_Synechocystis sp. PCC6803_, downloaded from NCBI Genomes Database: https://www.ncbi.nlm.nih.gov/assembly; GenBank assembly accession: GCA_000009725.1; RefSeq: NC_009911.1; the genome has to be downloaded in fasta format, in our case [NC_009911.1.fasta](https://github.com/ginerorama/NtcA_bio-protocols_tutorial/blob/master/NC_000911.1.fasta) using bowtie2 program. First, we need to create an index of our reference genome using the bowtie2-build function of Bowtie2. bowtie2-build output a set of 6 files with suffixes (.1.bt2, .2.bt2,.3.bt2, .4.bt2, .rev.1.bt2, and .rev.2.bt2) that constitute the index. The original genome sequence FASTA file are no longer used by Bowtie2 once the index is built. After that we can run Bowtie2 with default parameters. The output file from Bowtie2 is in the Sequence Alignment Map format (.SAM) and contains all the alignment information, A general command line example for bowtie2:

### Genome index generation:

>_:$ bowtie2-build  path_to_genome_reference  genome_index_

### Arguments: 
* _path_to_genome_reference:_ the system path to the file containing the reference genome downloaded from ncbi in fasta format. 
* _Genome_index:_ The basename of the index files to write. (Name.1.bt2, Name.2.bt2, Name.3.bt2, Name.4.bt2, Name.rev.1.bt2, and Name.rev.2.bt2)

### in our case:

>_:$ bowtie2-build  NC_000911.1.fasta  Synechocystis_

					
### Genome alignment:
>_:$ Bowtie2  -x  basename_genome_index   -U  sequence_reads.fastQ  -S  alignment_file.sam_

### Arguments:
* _-x basename_genome_index:_ The basename of the index for the reference genome. The basename is the name of any of the index files but not including the final 1.bt2 /. rev.1.bt2 / etc.

* _-U sequence_reads.fastQ:_ File containing the unpaired reads to be aligned.

* _-S alignment_file.sam:_  File to write and save SAM alignments to.

### Line command to align the 4 ChIP-samples with bowtie2:
 
>_:$ Bowtie2  -x  Synechocystis  -U  N_ChIP.fastq  -S  N_ChIP.sam_

output:  
`429422 reads; of these:´   
  `429422 (100.00%) were unpaired; of these:`   
    `146495 (34.11%) aligned 0 times`   
    `275673 (64.20%) aligned exactly 1 time`   
    `7254 (1.69%) aligned >1 times`   
`65.89% overall alignment rate`   


>_:$ Bowtie2  -x  Synechocystis  -U  N_Input.fastq  -S  N_Input.sam_