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

We end up with large bam files that make computation slow and memory intense. To minimise time and computational resources, we will filter the BAM files using filterBAM for each sample mapped against each database. Exemplary as before: 

```
cat sample.list | parallel -j 2 'filterBAM reassign --bam {}.vert_mam.1.bam -t 4 -i 1 -A 90 -m 20G -n 3 -o {}.vert_mam.1.reassign.bam &> {}.vert_mam.1.reassign.log.txt
.
.
.
cat sample.list | parallel -j 2 'filterBAM reassign --bam {}.vert_mam.10.bam -t 4 -i 1 -A 90 -m 20G -n 3 -o {}.vert_mam.10.reassign.bam &> {}.vert_mam.10.reassign.log.txt
```
Function:
  - ```--bam ``` bam input file
  - ```-t ``` number of threads 
  - ```-i ``` number of iterations for the EM-algorithm 
  - ```-A ``` minimum of read ANI (Average Nucleotide Identity)
  - ```-m ``` maximum memory allocation for sorting (per thread)
  - ```-n ``` minimum read count per reference 
  - ```-o ``` output bam 

Afterwards, we merge all remaining bam files for one sample with ``` samtools ``` to one bam file.

```
time cat sample.list | parallel -j 2 'samtools merge  {}.*.reassign.bam {}.comp.reassign.bam -@ 24'
``` 
The next step is to complete a second filtering step for each BAM file per sample ID. The first filter uses an EM-algorithm to decide on the best or set of best alignments (see: https://github.com/genomewalker/bam-filter)
``` 
cat sample.list | parallel -j 2 'filterBAM reassign --bam {}.comp.reassign.bam -t 4 -i 0 -A 92 -m 20G -n 10 -o {}.comp.reassign2.bam  &> {}.comp.reassign2.log.txt'
```
Function:
  - ```--bam ``` bam input file
  - ```-t ``` number of threads 
  - ```-i ``` number of iterations for the EM-algorithm 
  - ```-A ``` minimum of read ANI (Average Nucleotide Identity)
  - ```-m ``` maximum memory allocation for sorting (per thread)
  - ```-n ``` minimum read count per reference 
  - ```-o ``` output bam 

The second filtering step for filterBAM provides statistic outputs for further analysis:
```
cat sample.list | parallel -j 5 'filterBAM filter -e 0.6 -m 8G -t 4 -n 10 -A 92 -a 95 -N --bam {}.comp.reassign2.bam --stats {}.comp.reassign2.stats.tsv.gz --stats-filtered {}.comp.reassign2.stats-filtered.tsv.gz --bam-filtered {}.comp.reassign2.filtered.bam'
```
Function:
  - ```-e ``` minimum normalised entropy for a read (**Note: how is it calculated?)**
  - ```-m ``` maximum memory allocation per thread for sorting
  - ```-t ``` number of threads 
  - ```-n ``` minimum read count per reference
  - ```-A ``` minimum read ANI (Average Nucleotide Identity) 
  - ```-a ``` minimum average read ANI (Average Nucleotide Identity) per reference
  - ```-N ``` sort bam file by read names
  - ```--bam ``` input bam 
  - ```--stats ``` output statistics per reference in TSV format
  - ```--stats-filtered ``` output statistics per reference in TSV format
  - ```--bam-filtered ``` output bam after filtering

## 3. metaDMG taxonomic classification

The next step is to run the LCA (lowest common ancestor) algorithm to assign the reads to a taxonomic group. In principle, an LCA looks through all the references a read has mapped to (after filtering) and finds the lowest common taxonomical ancestor. For example, a read maps equally well to a position in the brown bear and the black bear genome. The LCA would classify the read at a genus level, as that would be the black and brown bears' common taxonomic group. 

The command will prepare all metaDMG standard output files (see: https://github.com/metaDMG-dev/metaDMG-cpp).
```
cat sample.list | parallel -j 10 '/projects/lundbeck/people/npl206/programmes/ngsDMG/metaDMG-cpp/metaDMG-cpp lca --names /projects/wintherpedersen/data/ncbi_taxonomy_01Oct2022/names.dmp --nodes /projects/wintherpedersen/data/ncbi_taxonomy_01Oct2022/nodes.dmp --acc2tax /projects/wintherpedersen/data/ncbi_taxonomy_01Oct2022/combined_accession2taxid_20221112.gz --sim_score_low 0.95 --sim_score_high 1.0 --how_many 30 --weight_type 1 --fix_ncbi 0 --threads 4 --bam {}.comp.reassign2.filtered.bam --out_prefix {}.comp.reassign2.filtered'
```
###Function: 
  -``` --names ``` NCBI taxonomy file
  -``` --nodes ``` NCBI taxonomy file
  -``` --acc2tax ``` NCBI taxonomy file (identifies the taxon ID for each assession number)
  -``` --sim_score_low ``` minimum similarity score for an alignment to the reference (from 0 to 1)
  -``` --sim_score_high ``` maximum similarity score for an alignment to the reference (from 0 to 1)
  -``` --how_many ``` ???
  -``` --weight_type ``` ???
  -``` --fix_ncbi ``` ???
  -``` --threads ``` number of threads per run
  -``` --bam ``` input bam file
  -``` --out_prefix ``` output prefix

The next step is to use the misincorporated bases files ({}.comp.reassign2.filtered.bdamage.gz) to extract the observed DNA damage pattern (C->T on the forward strand and G->A on the reverse strand). 
```
cat sample.list | parallel -j 10 '/projects/lundbeck/people/npl206/programmes/ngsDMG/metaDMG-cpp/metaDMG-cpp dfit {}.comp.reassign2.filtered.bdamage.gz --threads 6 --names /projects/wintherpedersen/data/ncbi_taxonomy_01Oct2022/names.dmp --nodes /projects/wintherpedersen/data/ncbi_taxonomy_01Oct2022/nodes.dmp --showfits 2 --nopt 10 --nbootstrap 20 --doboot 1 --seed 1234 --lib ds --out {}.comp.reassign2.filtered'
```
###Function: 
  -``` --threads ``` number of threads per run
  -``` --names ``` NCBI taxonomy file
  -``` --nodes ``` NCBI taxonomy file
  -``` --showfits ``` ???
  -``` --nopt ``` ???
  -``` --nbootstrap ``` ???
  -``` --doboot ``` ???
  -``` --seed ``` random seed 
  -``` --lib ``` specification of the library, either double-stranded or single-stranded 
  -``` --out ``` output prefix

Next is merging the two outputs (the lca and the dfit statistics). The general input file is still the misincorporation file ending with ```.bdamage.gz```. 
```
cat sample.list | parallel -j 10 '/projects/lundbeck/people/npl206/programmes/ngsDMG/metaDMG-cpp/metaDMG-cpp aggregate {}.comp.reassign.filtered.bdamage.gz --nodes /projects/wintherpedersen/data/ncbi_taxonomy_01Oct2022/nodes.dmp --names /projects/wintherpedersen/data/ncbi_taxonomy_01Oct2022/names.dmp --lcastat {}.comp.reassign2.filtered.stat.gz --dfit {}.comp.reassign2.filtered.dfit.gz'
```
###Function:
  -``` --names ``` NCBI taxonomy file
  -``` --nodes ``` NCBI taxonomy file
  -``` --lcastat ``` metaDMG LCA output file ending in ```.stat.gz```
  -``` --dfit ``` metaDMG dfit output file ending in ```.dfit.gz```
  
To make the output files workable for further analysis and plotting, they are being merged and converted into TSV (tab-separated) files. All the files per sample are now merged into one. We end with two output files. First, the metaDMG data files, which include the taxonomic assignments for the reads as well as the damage profiles per identified taxonomic taxa (**metadmg_data_final.tsv**). The second output is the statistics about said alignments per reference (**bam-filter_stats.tsv**). 

```
for file in  *.bdamage.gz.stat.gz ;  do echo "$file"; zcat "$file" | tail -n +2| awk -v filename="$file" '{print filename "\t" $0}' >> metadmg_data2.tsv ; done
zcat *.bdamage.gz.stat.gz | head -1 > metadmg_header.tsv
cat metadmg_header.tsv metadmg_data2.tsv > metadmg_data_final.tsv

for file in  *.comp.reassign2.stats.tsv.gz  ;  do echo "$file"; zcat "$file" | awk -v filename="$file" '{print filename "\t" $0}' >> bam-filter_stats2.tsv ; done
grep 'reference' bam-filter_stats2.tsv -v > bam-filter_stats2_data.tsv
head -1 bam-filter_stats2.tsv > header.tmp
cat header.tmp bam-filter_stats2_data.tsv > bam-filter_stats.tsv
```

The two output TSV files are ready for further analysis!





