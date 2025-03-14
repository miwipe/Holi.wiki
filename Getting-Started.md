
Create two (acad-euks_1 and acad-euks_2) environment files and here after the corresponding conda environment. 
First use a text editor in the terminal, it could be vi/vim/nano, copy and paste the content in the box below and save the file as acad-euks_1.yaml. 

**env_1**
```
name: env_1
channels:
  - conda-forge
  - bioconda
  - defaults
dependencies:
  - python>=3.8,<=3.9
  - Cython>=0.29.24
  - pip
  - pip:
      - pyrle>=0.0.31
      - pyranges>=0.0.112
      - kneed>=0.8.1
      - matplotlib>=3.6.0
  - samtools
  - bowtie2
  - r-base
  - r-ggplot2
  - fastp
  - vsearch
  - sga
  - seqtk
  - fasta-splitter
  - datamash 
```

Now repeat the same here but calling the files env_2.yaml. 

**env_2**
```
name: env_2
channels:
  - conda-forge
  - bioconda
  - defaults
dependencies:
- beast2=2.6.3=hf1b8bbb_0
- mafft=7.475=h516909a_0
- raxml-ng=1.0.1=h7447c1b_0
- tabview
- angsd
- samtools
- epa-ng
- gappa
```

Lets create both environments (NOTE! that each will take a bit of time ~5 min)! 
```
conda env create -f env_1.yaml
conda env create -f env_2.yaml
```
and then activate the first environment
```
conda activate env_1.yaml
```

Lastly, we will install bam-filter in the env_1 using pip
```
pip install bam-filter
```

For your information we have also installed the following programmes that are not part of the conda packages:
```
pathPhynder https://github.com/ruidlpm/pathPhynder
Bamcov https://github.com/fbreitwieser/bamcov
metaDMG-cpp https://github.com/metaDMG-dev/metaDMG-cpp
ngsLCA https://github.com/miwipe/ngsLCA
Euka https://github.com/grenaud/vgan
```

The dataset we are going to play with is downscaled from raw data, and 10 mill. reads were extracted from a QCed, dereplicated, low complexity trimmed fastq file. It has further been spiced up with a few surprises. Raw data can be downloaded here. But please don
```
ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR104/077/ERR10493277/ERR10493277_1.fastq.gz
ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR104/077/ERR10493277/ERR10493277_2.fastq.gz
```