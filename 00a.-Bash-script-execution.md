## Run Holi from a fresh checkout

Holi takes a configuration file and a sample list. Run it from your project working directory, where it writes the preprocessing FASTQs and fastp reports. The examples below use the Holi repository root as that directory.

### 1. Clone the repository and set up the environment

```bash
git clone https://github.com/miwipe/Holi.git
cd Holi

conda env create -f bin/holi.yml
conda activate holi

cp bin/config.yml config.yml
```

Check which executables your shell finds and confirm that Unicorn supports the Stage 8 multi-rank command.

```bash
command -v bowtie2 samtools parallel fastp vsearch sga seqtk unicorn metaDMG-cpp
bowtie2 --version
samtools --version
unicorn taxstats --help 2>&1 | grep -F -- '--ranks'
```

Stage 8 uses the `unicorn` executable on `PATH`. Some earlier stages call site-specific executables by absolute path. If you run outside the original cluster, check those paths in `bin/holi.sh` and use compatible local builds. [Holi environment](https://github.com/miwipe/Holi/blob/main/bin/holi.yml) · [Unicorn taxstats documentation](https://github.com/GeoGenetics/unicorn/blob/dev2/README.md#taxstats)

### 2. Configure paths and prepare the sample list

Edit `config.yml` before running. Set `INPATH` to the raw FASTQ directory and set `RESULT_PATH`, `MICROB_OUT`, `EUK_OUT`, `LOGS`, `LOG_FILE`, and `TMP` for your project. Update the `DB_PATH*` and `TAX_PATH*` values to match your reference indexes, taxonomy files, and accession maps.

Write config keys at the start of each line in `KEY: value` format. Put comments on separate lines.

Create `sample.list` with one sample ID per line and no header.

```text
LIB001
LIB002
```

By default, Holi looks for `<sample>*R1*.fastq.gz` and `<sample>*R2*.fastq.gz` under `INPATH`. Use sample IDs that match one file per mate. With `--single-end`, Holi expects exactly one file matching `*_<sample>_*R1*_001.fastq.gz`. [3. Data Preprocessing QC](https://github.com/miwipe/Holi/wiki/3.-Data-Preprocessing-QC)

### 3. Start the pipeline

Pass the config and sample list first, followed by any options.

```bash
bash bin/holi.sh config.yml sample.list
```

For single-end reads, add `--single-end`. For microbial splitting with metaDMG instead of the default getRTax method, add `--lca-assignment`.

## Pipeline stages and outputs

| Stage | What Holi runs | Main outputs |
| --- | --- | --- |
| 1 | fastp trimming and paired-end merging, vsearch deduplication, then SGA low-complexity filtering | `<sample>.ppm.vs.d4.fq.gz` and `<sample>.fastp.report.html` in the working directory |
| 2 | Bowtie2 mapping against seven microbial reference chunks, followed by coordinate sorting and merging | `$MICROB_OUT/<sample>.gtdb.merged.bam` |
| 3 | Microbial read splitting with getRTax or metaDMG LCA | `$MICROB_OUT/<sample>.bact_reads.fq.gz` and `$EUK_OUT/<sample>.euk.fastq.gz` |
| 4 | Bowtie2 mapping against the eukaryotic catalog, mitochondria, phyloNorway, core nucleotide, and plastid references | Per-reference-set BAMs under `$EUK_OUT` |
| 5 | Compact BAM headers, sort alignments by read name, and merge | `$EUK_OUT/<sample>.comp.bam` |
| 6 | Unicorn `alnfilt` and `refstats` | `$EUK_OUT/<sample>.alnfilt.bam`, `<sample>.alnfilt.unicorn.bam`, and `<sample>.comp.unicorn.refstats` |
| 7 | metaDMG `lca`, `dfit`, and `aggregate` | `$EUK_OUT/<sample>.sort.comp.filtered.agg.stat.gz` |
| 8 | Coordinate-sort the filtered BAM and run Unicorn `taxstats --ranks family,genus,species` in one pass | `$EUK_OUT/<sample>.comp.filtered.<rank>.tsv.gz` and `<sample>.comp.filtered.<rank>.readlengths.tsv.gz` for each rank |

Stage 6 uses `ALLTOP` and an ANI range of 93–100% by default. Stages 7 and 8 both read `<sample>.alnfilt.bam` and sort it for their respective tools. Set `TAXSTATS_ACC2TAX` in the shell to use a prebuilt plain or gzip accession map for Stage 8. [5. Taxonomic Classification](https://github.com/miwipe/Holi/wiki/5.-Taxonomic-Classification)

## Resume, rerun, or stop at a stage

With no start-stage option, Holi checks the expected outputs for every sample and starts at the first stage it considers incomplete. Use `--from-stage N` or `--force-stage N` to start explicitly at stage `N`. Use `--to-stage N` to set the last stage, inclusive.

### Rerun metaDMG and taxstats

Run from Stage 7 when `<sample>.comp.bam` and `<sample>.alnfilt.bam` already exist for every sample.

```bash
bash bin/holi.sh config.yml sample.list --from-stage 7 \
  --skip-preprocessing-cleanup --skip-gtdb-cleanup --skip-euk-cleanup
```

### Rerun taxstats only

Use this to regenerate the rank-level tables with the new multi-rank command. It requires the same existing BAMs.

```bash
bash bin/holi.sh config.yml sample.list --force-stage 8 \
  --skip-preprocessing-cleanup --skip-gtdb-cleanup --skip-euk-cleanup
```

Stage 8’s resume check accepts gzip and plain-text copies of its six tables, as well as complete sets of legacy `.taxstats` tables. The skip flag for Stage 8 is `--skip-unicorn-tidstats`.

### Run single-end data through Stage 6 and retain intermediates

```bash
bash bin/holi.sh config.yml sample.list --single-end --to-stage 6 \
  --skip-preprocessing-cleanup --skip-gtdb-cleanup --skip-euk-cleanup
```

### Current resume checks

- **Stage 6 auto-detection** looks for `<sample>.comp.filtered.bam`, while Stage 6 writes `<sample>.alnfilt.bam` and `<sample>.alnfilt.unicorn.bam`. If the Stage 6 outputs are present and you want to continue downstream, start explicitly at Stage 7 or 8.
- **The merged BAM check** requires `<sample>.comp.bam` for every sample even when Stage 5 is skipped. This also affects a fresh run with `--to-stage` below 5. For standalone preprocessing or microbial mapping, use the commands on the corresponding wiki pages.
- **`--storage-friendly`** can remove `<sample>.comp.bam` after Stage 6. Keep this BAM if you plan to use the downstream rerun commands above.

## Run long jobs

On a workstation, use `tmux` or `screen` to keep the session running after disconnecting. On Slurm, submit `bash bin/holi.sh config.yml sample.list` from a batch script that starts in your Holi working directory and activates the `holi` environment. Set the CPU, memory, and wall-time requests for your project and cluster.

For mapping stages, `THREADSP × THREADS` is a starting estimate for CPU use. Some tools use their own thread settings, and concurrent sorting or taxonomy jobs can also increase memory and scratch-space use. Check the per-sample logs in `LOGS` if a stage fails. [Slurm batch submission](https://slurm.schedmd.com/sbatch.html)

For the separate production Butteracid Slurm launcher and QC workflow, see [6.1 Butteracid QC](https://github.com/miwipe/Holi/wiki/6.1-Postprocessing-pipeline%3A-Butteracid-%E2%80%90-QC-%28under-active-development%29).