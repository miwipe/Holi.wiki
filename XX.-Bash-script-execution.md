# Holi tutorial: from clone to running the prefilter pipeline

This guide explains how to:
1) clone the Holi repo into your working folder
2) create the holi conda environment from `holi.yml`
3) create sample.list with your sample names
4) run long jobs safely (screen, tmux, nohup, Slurm)
5) set up `config.yml` with correct paths to folders, databases, and taxonomies
6) test that all tools are installed and print versions
7) run `holi_prefilter.sh` with different options and understand why you would use them


# 1) Clone the repo into your working folder

Go to where you want Holi installed, then clone and enter the repo:
```
    cd /projects/caeg/people/$USER/laos/20251229_A00706_1025_BHNH3KDSXF_SS202_SS204
    git clone https://github.com/miwipe/Holi.git
    cd Holi
```
Optional: list key files (scripts and YAML files):
```
    find . -maxdepth 3 -type f \( -name "*.yml" -o -name "*.yaml" -o -name "*.sh" \) | sort
```

# 2) Create the `conda` environment from `holi.yml`

2.1 Create the environment

If `holi.yml` is in the repo (or you have your updated one), run:
```
    conda env create -f holi.yml
    conda activate holi
```
If you prefer `mamba`:
```
    mamba env create -f holi.yml
    conda activate holi
```
(Depending on the cluster, "mamba activate holi" may or may not exist. "conda activate holi" is always safe.)

2.2 Confirm you are in the right environment
```
    echo "$CONDA_DEFAULT_ENV"
    which python
```
Expected:
- CONDA_DEFAULT_ENV prints holi
- which python points into .../envs/holi/bin/python


# 3) Create sample.list

`sample.list` is a plain text file with one sample name per line.
These names must match your FASTQ naming scheme because the pipeline searches for:

- ${INPATH}/<sample>*R1*.fastq.gz
- ${INPATH}/<sample>*R2*.fastq.gz

3.1 If your FASTQs are Illumina-style (common)

Example filenames:
- SS202_S1_L001_R1_001.fastq.gz
- SS202_S1_L001_R2_001.fastq.gz

Create sample.list by taking the part before the first underscore:
```
    ls *R1_001.fastq.gz | cut -f1 -d_ | sort -u > sample.list
```
Check it:
```
    head sample.list
    wc -l sample.list
```
3.2 If your naming is different

Make sure the sample name you put in sample.list uniquely matches both R1 and R2 files.

Quick sanity check:
```
    sample=$(head -n 1 sample.list)
    ls "${INPATH}/${sample}"*R1*.fastq.gz
    ls "${INPATH}/${sample}"*R2*.fastq.gz
```

# 4) Run in screen (and alternatives)

Long jobs can be interrupted by SSH disconnects. Use one of these approaches.

Option A: screen

Start:
```
    screen -S holi
```
Detach: Ctrl-a then d
Reattach later:
```
    screen -r holi
```
Option B: tmux

Start:
```
    tmux new -s holi
```
Detach: Ctrl-b then d
Reattach:
```
    tmux attach -t holi
```
Option C: nohup (run in background)
```
    nohup ./holi_prefilter.sh config.yml sample.list > holi.run.log 2>&1 &
    disown
```
Monitor:
```
    tail -f holi.run.log
```
Option D: Slurm batch job (recommended on HPC, please note, this script is suboptimal as a slurm discpatch job, and a proper setup up should be created instead!)

Create `run_holi.slurm`:
```
    cat > run_holi.slurm <<'EOF'
    #!/bin/bash
    #SBATCH --job-name=holi
    #SBATCH --cpus-per-task=80
    #SBATCH --mem=500G
    #SBATCH --time=24:00:00
    #SBATCH --output=holi.%j.out
    #SBATCH --error=holi.%j.err

    set -euo pipefail

    source ~/miniconda3/etc/profile.d/conda.sh
    conda activate holi

    cd /path/to/your/run_folder
    ./holi_prefilter.sh config.yml sample.list --skip-preprocessing
    EOF
```
Submit:
```
    sbatch run_holi.slurm
```

# 5) Set up config.yml

5.1 Important: Holi’s config parser is strict

holi_prefilter.sh reads config values with a grep like:
grep "^KEY:" config.yml

This means:
- Keys must start at the beginning of the line (no indentation).
- Use KEY: value format.
- Avoid inline comments on the same line as values.

5.2 Minimum keys you should define

Even if some mapping blocks are commented out, the script still uses these for output/logging:

- LOG_FILE
- THREADSP  (how many samples GNU parallel processes at once)
- THREADS   (threads used per tool call, e.g. bowtie2 and samtools)
- INPATH    (where FASTQs live)
- RESULT_PATH, MICROB_OUT, EUK_OUT, LOGS (output folders)

5.3 Config template

Edit all paths to match your system:
```
    LOG_FILE: /projects/caeg/people/npl206/laos/holi/logs/holi_master.log

    THREADSP: 3
    THREADS: 12

    INPATH: /projects/caeg/people/npl206/laos/20251229_A00706_1025_BHNH3KDSXF_SS202_SS204/fastq

    RESULT_PATH: /projects/caeg/people/npl206/laos/holi/results
    MICROB_OUT: /projects/caeg/people/npl206/laos/holi/results/microb
    EUK_OUT: /projects/caeg/people/npl206/laos/holi/results/euk
    LOGS: /projects/caeg/people/npl206/laos/holi/logs

    # Databases (needed once you enable mapping sections)
    DB_PATH: /path/to/euk_db/index_prefix
    DB_PATH_clean: /path/to/clean_db_folder
    DB_PATH_Norwary: /path/to/phylonorwary/index_prefix
    DB_PATH_bac: /path/to/gtdb_chunks/index_prefix

    # Taxonomy (needed for metaDMG, unicorn, getRTax steps)
    TAX_PATH_NCBI: /path/to/ncbi_taxonomy
    TAX_PATH_BAC: /path/to/bac_taxdump
    TAX_PATH_BAC_ACC: /path/to/acc2tax_files
```
5.4 Verify the critical taxonomy files exist
```
    ls -lh "$TAX_PATH_NCBI/taxdump/names.dmp" "$TAX_PATH_NCBI/taxdump/nodes.dmp"
    ls -lh "$TAX_PATH_NCBI"/*.acc2taxid.gz
```

# 6) Test that all tools are installed (print versions)

Activate the environment:
```
    conda activate holi
```
Run the tool test script:
```
    ./test_tools_safe.sh
```
You should see:
- tool path (should be inside .../envs/holi/bin/...)
- a version string (or help header for tools like seqtk)

If something shows NOT FOUND on PATH, install it into the environment and re-run the test.


# 7) Run holi_prefilter.sh

7.1 Make the script executable
```
    chmod +x holi_prefilter.sh
```
7.2 Basic run
```
    ./holi_prefilter.sh config.yml sample.list
```
7.3 Skip preprocessing (fastp, vsearch, sga)

Use this if you already have preprocessed files (for example, *.ppm.vs.d4.fq.gz) and want to re-run later steps quickly:
```
    ./holi_prefilter.sh config.yml sample.list --skip-preprocessing
```
Why use this:
- preprocessing can be time-consuming
- you can iterate on filtering and taxonomy without redoing trimming, duplicate removal, and complexity filtering

7.4 Use the unicorn branch instead of filterBAM
```
    ./holi_prefilter.sh config.yml sample.list --unicorn
```
Why use this:
- selects unicorn-based filtering and statistics
- useful if your workflow expects unicorn outputs and thresholds

7.5 About --lca-assignment

holi_prefilter.sh supports --lca-assignment, but whether it has any effect depends on which blocks are enabled in your local holi_prefilter.sh.
If you later enable the GTDB mapping sections, --lca-assignment switches to a metaDMG LCA-based read selection workflow instead of the getRTax path.


# 8) Common pitfalls (and fixes)

8.1 Wrong environment or PATH contamination

Always confirm you are in the correct env:
```
    echo "$CONDA_DEFAULT_ENV"
    which bowtie2 samtools
```
8.2 Config keys not found (due to indentation)

Keys must start at column 1:

Correct:
    THREADS: 12

Incorrect:
      THREADS: 12

8.3 Options placement

Call the script like:
```
    ./holi_prefilter.sh config.yml sample.list --skip-preprocessing
```
Avoid placing options before the required arguments.


# 9) Example quick start command sequence
```
    git clone https://github.com/miwipe/Holi.git
    cd Holi

    conda env create -f holi.yml
    conda activate holi

    ls /path/to/fastq/*R1*.fastq.gz | awk -F'/' '{print $NF}' | cut -f1 -d_ | sort -u > sample.list

    vim config.yml

    ./test_tools_safe.sh

    ./holi_prefilter.sh config.yml sample.list --skip-preprocessing
```