# Getting started

For nearly all steps, we will be working in a command line interface, all steps below has been tested on a Mac Book Pro and Linux server.  

We will use [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) to install and manage our tools when possible.  

Conda is an open-source package and environment management system that simplifies software installation and dependency management, particularly for Python and data science applications. It allows users to install, update, and manage software packages while also enabling the creation of isolated environments to prevent conflicts between dependencies. Conda supports multiple programming languages, including Python and R, making it a versatile tool for scientific computing. Users can create a new environment with a specific Python version, activate it, and install necessary packages with simple commands. This approach ensures reproducibility and flexibility in managing different projects with varying requirements.


Let's create two (env_1 and env_2) environment files and hereafter the corresponding conda environment. 
First, use a text editor in the terminal, it could be vi/vim/nano, copy and paste the content in the box below and save the file as env_1.yaml. 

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

Below are a single sample (paired-end) data for tests.
```
ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR104/077/ERR10493277/ERR10493277_1.fastq.gz
ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR104/077/ERR10493277/ERR10493277_2.fastq.gz
```