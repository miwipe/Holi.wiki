Your script looks **functionally consistent now** ✅ (flags are defined + parsed correctly, and the “skip-*cleanup” logic is coherent). The only remaining small mismatch is **just wording**:

* In the **preprocessing cleanup** `else` block you still print:

  > `use --cleanup-preprocessing to enable`

  but now it’s controlled by `--skip-preprocessing-cleanup`. So change that message to:

  > `Skipping preprocessing cleanup (--skip-preprocessing-cleanup).`

* Same for **GTDB cleanup** else message: it still mentions `--cleanup-gtdb-bams`—should be `--skip-gtdb-cleanup`.

* Same for **euk cleanup** else message: it mentions `--cleanup-mapping-bams`—should be `--skip-euk-cleanup`.

Everything else in the snippet you posted looks good.

---

Below is your README with the gaps filled **while keeping your structure and wording as intact as possible**, and adding practical “how to run” guidance (flags, resuming, cleanup behavior, logs, expected outputs).

---

# Holi tutorial: from clone to running the prefilter pipeline

This guide explains how to:

1. clone the Holi repo into your working folder
2. create the holi conda environment from `holi.yml`
3. create sample.list with your sample names
4. run long jobs safely (screen, tmux, nohup, Slurm)
5. set up `config.yml` with correct paths to folders, databases, and taxonomies
6. test that all tools are installed and print versions
7. run `holi_prefilter.sh` with different options and understand why you would use them

**What Holi does (high level):**

* **Preprocessing**: fastp merge + trim → vsearch duplicate removal → sga low-complexity filtering → produces `*.ppm.vs.d4.fq.gz`
* **Microbial mapping (GTDB)**: bowtie2 mapping to 7 chunks → sort → merge → produces `MICROB_OUT/<sample>.gtdb.merged.bam`
* **Microbial read splitting**: classify (getRTax or metaDMG lca) → write bacterial read IDs → create bacterial + euk FASTQs
* **Euk mapping**: bowtie2 mapping to euk DB parts + mito + phyNor + core_nt + plastid → produces many `*.bam`
* **Compress/sort/merge**: compress mapping BAMs + sort + merge to `EUK_OUT/<sample>.comp.bam`
* **Filtering**: either filterBAM or unicorn branch → produces `EUK_OUT/<sample>.comp.filtered.bam`
* **metaDMG**: lca/dfit/aggregate on filtered BAMs
* **unicorn tidstats**: per-taxID stats

**Important behaviour (cleanup defaults):**

* By default the script **cleans up intermediates** once “final” files exist.
* You can disable cleanup with:

  * `--skip-preprocessing-cleanup`
  * `--skip-gtdb-cleanup`
  * `--skip-euk-cleanup`

This is helpful for restarting mid-script without having to comment out earlier sections.

---

# 1) Clone the repo into your working folder

Go to where you want Holi installed, then clone and enter the repo:

```bash
cd /projects/caeg/people/$USER/laos/20251229_A00706_1025_BHNH3KDSXF_SS202_SS204
git clone https://github.com/miwipe/Holi.git
cd Holi
```

Optional: list key files (scripts and YAML files):

```bash
find . -maxdepth 3 -type f \( -name "*.yml" -o -name "*.yaml" -o -name "*.sh" \) | sort
```

Optional: check what branch/commit you’re running (useful for reproducibility):

```bash
git status
git rev-parse --short HEAD
```

---

# 2) Create the `conda` environment from `holi.yml`

## 2.1 Create the environment

If `holi.yml` is in the repo (or you have your updated one), run:

```bash
conda env create -f holi.yml
conda activate holi
```

If you prefer `mamba`:

```bash
mamba env create -f holi.yml
conda activate holi
```

(Depending on the cluster, "mamba activate holi" may or may not exist. "conda activate holi" is always safe.)

## 2.2 Confirm you are in the right environment

```bash
echo "$CONDA_DEFAULT_ENV"
which python
```

Expected:

* CONDA_DEFAULT_ENV prints `holi`
* which python points into `.../envs/holi/bin/python`

---

# 3) Create sample.list

`sample.list` is a plain text file with one sample name per line.
These names must match your FASTQ naming scheme because the pipeline searches for:

* `${INPATH}/<sample>*R1*.fastq.gz`
* `${INPATH}/<sample>*R2*.fastq.gz`

## 3.1 If your FASTQs are Illumina-style (common)

Example filenames:

* SS202_S1_L001_R1_001.fastq.gz
* SS202_S1_L001_R2_001.fastq.gz

Create sample.list by taking the part before the first underscore:

```bash
ls *R1_001.fastq.gz | cut -f1 -d_ | sort -u > sample.list
```

Check it:

```bash
head sample.list
wc -l sample.list
```

## 3.2 If your naming is different

Make sure the sample name you put in sample.list uniquely matches both R1 and R2 files.

Quick sanity check:

```bash
sample=$(head -n 1 sample.list)
ls "${INPATH}/${sample}"*R1*.fastq.gz
ls "${INPATH}/${sample}"*R2*.fastq.gz
```

**If those `ls` commands match multiple unrelated samples**, your sample prefix is too short. Use a longer prefix (or a different parsing strategy).

---

# 4) Run in screen (and alternatives)

Long jobs can be interrupted by SSH disconnects. Use one of these approaches.

## Option A: screen

Start:

```bash
screen -S holi
```

Detach: Ctrl-a then d
Reattach later:

```bash
screen -r holi
```

## Option B: tmux

Start:

```bash
tmux new -s holi
```

Detach: Ctrl-b then d
Reattach:

```bash
tmux attach -t holi
```

## Option C: nohup (run in background)

```bash
nohup ./holi_prefilter.sh config.yml sample.list > holi.run.log 2>&1 &
disown
```

Monitor:

```bash
tail -f holi.run.log
```

## Option D: Slurm batch job (recommended on HPC)

**Note:** This script runs many `parallel` + multithreaded tools, so Slurm resource usage is easy to oversubscribe if you don’t match settings carefully. A proper “per-sample job array” is often better, but this works as a starting point.

Create `run_holi.slurm`:

```bash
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

# Example: resume from mapping (skip preprocessing)
./holi_prefilter.sh config.yml sample.list --skip-preprocessing
EOF
```

Submit:

```bash
sbatch run_holi.slurm
```

**Important:** set `THREADSP` and `THREADS` in config so that:

* total threads ≈ `THREADSP * THREADS`
* and does not exceed `--cpus-per-task`

Example: with 80 CPUs, use `THREADSP: 5` and `THREADS: 12` (≈60) or `THREADSP: 4` and `THREADS: 16` (≈64), etc.

---

# 5) Set up config.yml

## 5.1 Important: Holi’s config parser is strict

holi_prefilter.sh reads config values with a grep like:
`grep "^KEY:" config.yml`

This means:

* Keys must start at the beginning of the line (no indentation).
* Use `KEY: value` format.
* Avoid inline comments on the same line as values.

## 5.2 Minimum keys you should define

Even if some mapping blocks are skipped, the script still uses these for output/logging:

* LOG_FILE
* THREADSP  (how many samples GNU parallel processes at once)
* THREADS   (threads used per tool call, e.g. bowtie2 and samtools)
* INPATH    (where FASTQs live)
* RESULT_PATH, MICROB_OUT, EUK_OUT, LOGS (output folders)

## 5.3 Config template

Edit all paths to match your system:

```yaml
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

## 5.4 Verify the critical taxonomy files exist

```bash
ls -lh "$TAX_PATH_NCBI/taxdump/names.dmp" "$TAX_PATH_NCBI/taxdump/nodes.dmp"
ls -lh "$TAX_PATH_NCBI"/*.acc2taxid.gz
```

Also verify your DB index prefixes exist (example for bowtie2):

```bash
ls -lh "${DB_PATH}.1.bt2" 2>/dev/null || ls -lh "${DB_PATH}.1.bt2l"
```

(Depending on whether you built standard or large indexes.)

---

# 6) Test that all tools are installed (print versions)

Activate the environment:

```bash
conda activate holi
```

Run the tool test script:

```bash
./test_tools_safe.sh
```

You should see:

* tool path (should be inside `.../envs/holi/bin/...`)
* a version string (or help header for tools like seqtk)

If something shows NOT FOUND on PATH, install it into the environment and re-run the test.

**Extra sanity check:** run Holi with no args to ensure usage prints correctly:

```bash
./holi_prefilter.sh
```

---

# 7) Run holi_prefilter.sh

## 7.1 Make the script executable

```bash
chmod +x holi_prefilter.sh
```

## 7.2 Basic run

```bash
./holi_prefilter.sh config.yml sample.list
```

During the run, you should see coloured `[STEP]` / `[INFO]` messages and logs written under `$LOGS/`.

### Expected key outputs (per sample)

Depending on which blocks you run:

* Preprocessing final FASTQ:

  * `<sample>.ppm.vs.d4.fq.gz`  (in your working directory unless you move it)
* Microbial mapping:

  * `$MICROB_OUT/<sample>.gtdb.merged.bam`
* Euk split:

  * `$EUK_OUT/<sample>.euk.fastq.gz`
* Post-merge:

  * `$EUK_OUT/<sample>.comp.bam`
* Post-filter:

  * `$EUK_OUT/<sample>.comp.filtered.bam`
* metaDMG outputs:

  * `$EUK_OUT/<sample>.sort.comp.filtered.*` (bdamage/stat/dfit/agg files)
* unicorn tidstats:

  * `$EUK_OUT/<sample>.comp.filtered.unicorn.tidstats`

## 7.3 Skip preprocessing (fastp, vsearch, sga)

Use this if you already have preprocessed files (for example, `*.ppm.vs.d4.fq.gz`) and want to re-run later steps quickly:

```bash
./holi_prefilter.sh config.yml sample.list --skip-preprocessing
```

Why use this:

* preprocessing can be time-consuming
* you can iterate on filtering and taxonomy without redoing trimming, duplicate removal, and complexity filtering

## 7.4 Keep preprocessing intermediates (disable cleanup)

By default, Holi deletes `.ppm.fq`, `.ppm.vs.fq`, etc after `.ppm.vs.d4.fq.gz` exists.

If you want to debug preprocessing, keep intermediates:

```bash
./holi_prefilter.sh config.yml sample.list --skip-preprocessing-cleanup
```

## 7.5 Skip GTDB mapping (resume later steps)

If you already have `$MICROB_OUT/<sample>.gtdb.merged.bam` and want to re-run splitting or later:

```bash
./holi_prefilter.sh config.yml sample.list --skip-gtdb-mapping
```

## 7.6 Keep GTDB chunk BAMs (disable cleanup)

By default, Holi removes:

* `<sample>.gtdb.<n>.bam`
* `<sample>.gtdb.<n>.sorted.bam`

after `<sample>.gtdb.merged.bam` exists.

To keep them:

```bash
./holi_prefilter.sh config.yml sample.list --skip-gtdb-cleanup
```

## 7.7 Skip microbial split

This skips the bacterial/euk read ID workflows and FASTQ subsetting.
Use this if you already have:

* `$MICROB_OUT/<sample>.bact_reads*.txt` (or equivalent)
* `$EUK_OUT/<sample>.euk.fastq.gz`

```bash
./holi_prefilter.sh config.yml sample.list --skip-microbial-split
```

## 7.8 Skip euk mapping

Use this if you already have merged `.comp.bam` and want to redo filtering/metaDMG only:

```bash
./holi_prefilter.sh config.yml sample.list --skip-euk-mapping --skip-comp-merge
```

(You need both because euk mapping produces the mapping BAMs, and comp-merge turns them into `.comp.bam`.)

## 7.9 Skip compress/sort/merge stage (resume from existing .comp.bam)

If you already have:

* `$EUK_OUT/<sample>.comp.bam`

run:

```bash
./holi_prefilter.sh config.yml sample.list --skip-comp-merge
```

The script will still **check** that `.comp.bam` exists for all samples before continuing.

## 7.10 Keep euk mapping intermediates (disable cleanup)

By default Holi deletes euk mapping BAMs and their `.comp.*` derivatives after `.comp.bam` exists.

To keep them for debugging:

```bash
./holi_prefilter.sh config.yml sample.list --skip-euk-cleanup
```

## 7.11 Use the unicorn branch instead of filterBAM

```bash
./holi_prefilter.sh config.yml sample.list --unicorn
```

Why use this:

* selects unicorn-based filtering and statistics
* useful if your workflow expects unicorn outputs and thresholds

## 7.12 Skip bam filtering entirely (resume metaDMG later)

If you want to stop after creating `.comp.bam`:

```bash
./holi_prefilter.sh config.yml sample.list --skip-bam-filtering --skip-metadmg --skip-unicorn-tidstats
```

Or if you already have `.comp.filtered.bam` and only want metaDMG:

```bash
./holi_prefilter.sh config.yml sample.list --skip-preprocessing --skip-gtdb-mapping --skip-microbial-split --skip-euk-mapping --skip-comp-merge --skip-bam-filtering
```

(That assumes `.comp.filtered.bam` already exists from earlier.)

## 7.13 About --lca-assignment

`holi_prefilter.sh` supports `--lca-assignment`, but whether it has any effect depends on which blocks are enabled in your local script.
If you enable the GTDB mapping sections, `--lca-assignment` switches to a metaDMG LCA-based read selection workflow instead of the getRTax path.

---

# 8) Common pitfalls (and fixes)

## 8.1 Wrong environment or PATH contamination

Always confirm you are in the correct env:

```bash
echo "$CONDA_DEFAULT_ENV"
which bowtie2 samtools
```

## 8.2 Config keys not found (due to indentation)

Keys must start at column 1:

Correct:

```yaml
THREADS: 12
```

Incorrect:

```yaml
  THREADS: 12
```

## 8.3 Options placement

Call the script like:

```bash
./holi_prefilter.sh config.yml sample.list --skip-preprocessing
```

Avoid placing options before the required arguments.

## 8.4 Oversubscribing CPUs (very common)

If `THREADSP` is high and `THREADS` is high, you can overload a node.

Rule of thumb:

* total CPU use ≈ `THREADSP * THREADS`
* plus overhead for some steps (samtools, compression, etc.)

If jobs are slow or the node is overloaded, reduce `THREADSP` first.

## 8.5 FASTQ discovery problems

If Holi can’t find R1/R2 fastqs, check:

```bash
sample=$(head -n 1 sample.list)
ls "${INPATH}/${sample}"*R1*.fastq.gz
ls "${INPATH}/${sample}"*R2*.fastq.gz
```

---

# 9) Example quick start command sequence

```bash
git clone https://github.com/miwipe/Holi.git
cd Holi

conda env create -f holi.yml
conda activate holi

ls /path/to/fastq/*R1*.fastq.gz | awk -F'/' '{print $NF}' | cut -f1 -d_ | sort -u > sample.list

vim config.yml

./test_tools_safe.sh

./holi_prefilter.sh config.yml sample.list --skip-preprocessing
```

---

If you want, I can also add a tiny “**resume recipes**” block (e.g., “I have `.comp.bam` only”, “I have `.comp.filtered.bam` only”, etc.)—but the above already covers the common restart points with minimal changes to your original README.
