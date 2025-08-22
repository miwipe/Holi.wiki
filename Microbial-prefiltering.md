Microbial contamination is a common occurrence when classifying aeDNA samples. A way to minimise microbial contamination is explained below: 

##1. Mapping 
```
cat sample.list | parallel -j 3 "bowtie2 --threads 6 -k 1000 -D 15 -R 2 -N 1 -L 22 -i S,1,1.15 --np 1 --mp '1,1' --rdg '0,1' --rfg '0,1' --score-min 'L,0,-0.1' --mm --no-unal -x hires-organelles-viruses-smags/20240313/hires-organelles-viruses-smags.fas.gz -U {}.ppm.vs.d4.fq.gz | samtools view -bS - > {}.gtdb.bam 2> {}_gtdb.log.txt"
```

The microbial mapping is using the GTDB(https://gtdb.ecogenomic.org/), which is a curated database for microbial organisms. 
For computational time efficiency, the database is split into multiple parts. We map our data to each of the subdatabases, here we portray one database for the example. 
Function: 
  - ```--threads ``` number of allocated threads
  - ``` -k ``` number of valid alignments per read, sorted based on alignment score (Note: every alignment after the first has a SAM 'secondary' bit (which equals 256) set in its FLAGS field (see: https://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) 
  - ```-D ``` number of seed extensions that can fail 
  - ```-R ``` maximum number of reseed attemps
  - ```-N ``` number of mismatches allowed in a seed
  - ```-L ``` length of the seed substring 
  - ```-i ``` function to set the interval between seed substrings
  - ```--np ``` penalty for ambiguous characters in read or reference
  - ```--mp ``` max and min mismatch penalties
  - ```--rdg ``` read gap open and extend penalties
  - ```--rfg ``` reference gap open and extend penalties
  - ```--score-min ``` function to set minimum alignment score needed
  - ```-t ``` wall-clock time output
  - ```-x ``` bowtie2 index prefix
  - ``` -U ``` FASTQ input (unzipped)
  - ``` --no-unal ``` no output for unaligned reads
  - ``` --mm ``` memory-mapped I/O for multiple and parallel uses of bowtie2 indexes


All parameter explanations in more detail can be found in the Bowtie2 manual(https://bowtie-bio.sourceforge.net/bowtie2/manual.shtml). The specific parameters set for mismatches, penalties and seeding combine to allow a linear mapping strategy with 92% similarity between the reference and the read. 

The output from ```bowtie2``` is in SAM format and will be piped to samtools to convert it to BAM format with ```-bS```. Logfiles are produced per Sample ID and per database. 

Because we have our GTDB database in multiple chunks, we need to sort and merge the BAM files into one. 
```
cat sample.list | parallel -j 3 "for bam in {}.gtdb.*.bam; do \
    sorted_bam=$(basename \$bam .bam).sorted.bam; \
    samtools sort -@ 10 -m 4G -o \$sorted_bam \$bam; \
done"

cat sample.list | parallel -j 3 "samtools merge -@ 10 -f {}.gtdb.merged.bam {}.gtdb.*.sorted.bam"

```
The goal is to extract all reads from the original fastq file that map to/are assigned to the GTDB taxa Virus, Bacteria or Archaea, with a certain amount of similarity. Our bash script implemented two ways of identifying these reads. 

###1. LCA assignment with metaDMG
The 



