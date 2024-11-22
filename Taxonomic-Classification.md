## 1. Mapping 

As the first step of taxonomic classification, we need to map our preprocessed data (ending with the suffix ``` .ppm.vs.d4.fq ``` ) against reference databases. An example command for mapping to a vertebrate mammalian database is shown below: 

```
time cat sample.list | parallel -j 3 'bowtie2 --threads 24 -k 1000 -t -x /projects/wintherpedersen/data/refseq_30Aug2022/vertebrate_mammal/vert_mam.1 -U {}.ppm.vs.d4.fq --no-unal --mm -t | samtools view -bS - > {}.vert_mam.1.bam' &> vert_mam.1.log.txt
.
.
.
time cat sample.list | parallel -j 3 'bowtie2 --threads 24 -k 1000 -t -x /projects/wintherpedersen/data/refseq_30Aug2022/vertebrate_mammal/vert_mam.10 -U {}.ppm.vs.d4.fq --no-unal --mm -t | samtools view -bS - > {}.vert_mam.10.bam' &> vert_mam.10.log.txt
```

For computational time efficiency, the database is split into multiple parts. We map our data to each of the subdatabases. 
Function: 
  - ```--threads ``` number of allocated threads
  - ``` -k ``` number of valid alignments per read, sorted based on alignment score (Note: every alignment after the first has a SAM 'secondary' bit (which equals 256) set in its FLAGS field (see: https://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) 
  - ```-t ``` wall-clock time output
  - ```-x ``` bowtie2 index prefix
  - ``` -U ``` FASTQ input (unzipped)
  - ``` --no-unal ``` no output for unaligned reads
  - ``` --mm ``` memory-mapped I/O for multiple and parallel uses of bowtie2 indexes

The output from ```bowtie2``` is in SAM format and will be piped to samtools to convert it to BAM format with ```-bS```. Logfiles are produced per Sample ID and per database. **Note**: In the bash script, we list all commands for each subdatabase and map against more databases than those listed here as an example. 

## 2. Filtering

