## Trimming and QC of raw demultiplexed reads

Make a list of samples
```
ll *R1_001.fastq.gz | awk '{print $9}' | cut -f1 -d_ | uniq > sample.list
```
Trim all samples and remove reads less than 30Bp
```
cat sample.list | parallel -j 5  'fastp  -i {}*R1*.fastq.gz -I {}*R2*.fastq.gz -m --merged_out {}.ppm.fq -V --detect_adapter_for_pe -D --dup_calc_accuracy 5  -g -x -q 30 -e 25 -l 30 -y -c -p -h {}.fastp.report.html -w 1'
```
We then remove duplicates using **vsearch**
```
cat sample.list | parallel -j 20 'vsearch --fastx_uniques {}.ppm.fq --fastqout {}.ppm.vs.fq --minseqlength 30 --strand both'
```
**SGA** is used to remove complex reads like:
***ATATATATATATATATATATATATATATATATATATATATATATAT***

```
cat sample.list | parallel -j 20 'sga --dust {}.ppm.vs.fq > {}.ppm.vs.d4.fq'
cat sample.list | parallel -j 20 'gzip {}.ppm.vs.d4.fq' 
```

Once all jobs are done, delete the intermediate files
```
rm *.ppm.fq *.ppm.vs.fq






