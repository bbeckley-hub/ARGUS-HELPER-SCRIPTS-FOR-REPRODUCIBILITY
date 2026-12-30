# ARGUS-HELPER-SCRIPTS-FOR-REPRODUCIBILITY

**Turn ARGUS web & CLI queries into reproducible genomic analyses—anywhere.**

This repository provides copy-paste **Bash, Python, PowerShell, and HPC SLURM scripts** for users of the **ARGUS ESKAPEE Surveillance Ecosystem** (`SAURUS`, `ECLIPSE`, `KLEOS`, `ABYSS`, `PSEUDA`, `EMPIRE`, and `ENTROPY`).

Whether you are working on a **standard Windows/macOS/Linux laptop**, a **university HPC cluster**, or a **cloud VM**, these scripts help you go from a list of ARGUS genome accessions to downloaded sequences, reproduced typing results, and publication-ready phylogenies.

---

## 🎯 What Can You Do With These Scripts?

1. **Query & Export Accessions at Scale**
   * Filter 1M+ standardized ESKAPEE records using `*-cli` or `*-fsspec` (`pandas`) and export clean accession lists (`GCF_...`, `GCA_...`, `SRR...`).
2. **Download Genomes & Raw Reads Anywhere**
   * Cross-platform downloaders (`ncbi-datasets`, `entrez-direct`, `fasterq-dump` / `aria2c`) tuned for low-bandwidth laptops, Windows WSL/PowerShell, cloud instances, and high-throughput HPC nodes.
3. **Reproduce Official ARGUS Typing Pipelines**
   * Beginner (single-command) and advanced (batch/parallel) workflows to reproduce the exact pipelines powering ARGUS—such as **[`StaphScope`](https://github.com)** for *Staphylococcus aureus* (SAURUS)—and verify outputs against official ARGUS release tables.
4. **Run Downstream Genomics & Phylogenetics**
   * Ready-to-run wrappers and SLURM job templates for assembly (`Shovill`, `SPAdes`), annotation (`Bakta`, `Prokka`), core-genome alignment & SNP calling (`Snippy`, `Panaroo`), and tree building (`IQ-TREE`, `FastTree`).

---

## 📂 Planned Repository Structure

```
ARGUS-HELPER-SCRIPTS-FOR-REPRODUCIBILITY/
├── 01-query-and-export/          # Python & CLI scripts to filter ARGUS tables & export accession lists
├── 02-download-genomes/          # Cross-platform downloaders (Laptop, Windows/WSL, Cloud, HPC)
│   ├── laptop-low-bandwidth/     # Resumable, rate-limited scripts for standard computers
│   ├── windows/                  # PowerShell & WSL2 helper scripts
│   └── hpc-parallel/             # High-speed parallel fetchers with retry & MD5 verification
├── 03-reproduce-typing/          # Reproduce official ARGUS typing pipelines
│   ├── saurus-staphscope/        # Beginner & advanced StaphScope workflows + validation scripts
│   └── eskape-pipelines/         # Typing wrappers for ECLIPSE, KLEOS, ABYSS, PSEUDA, EMPIRE, ENTROPY
├── 04-downstream-analysis/       # Assembly, SNP calling, pangenome & phylogenetics
│   ├── assembly-shovill/         # Read QC (fastp) + Shovill assembly scripts
│   ├── snp-and-pangenome/        # Snippy core-SNP & Panaroo workflows
│   └── phylogeny-iqtree/         # IQ-TREE model selection & bootstrap tree scripts
└── 05-hpc-slurm-templates/       # Ready-to-submit SLURM batch scripts (array jobs, checkpoints)
```

🖥️ Choose Your Compute Environment


Environment	Best For	Recommended Starting Point
Standard Laptop (Linux / macOS)
	1–200 genomes, CLI queries, validation	02-download-genomes/laptop-low-bandwidth/
Windows PC (PowerShell / WSL2)
	Desktop users getting started without a server	02-download-genomes/windows/
University HPC (SLURM)
	500–50,000+ genomes, StaphScope batch runs, IQ-TREE	05-hpc-slurm-templates/
Cloud VM (AWS / GCP / Azure)
	On-demand burst compute & pangenome builds	02-download-genomes/hpc-parallel/



⚡ Quick-Start Workflow (End-to-End Example)

# 1. Query SAURUS CLI for your target sequence type or country and save accessions
saurus query --st ST8 --country "Ghana" --format tsv > st8_ghana_accessions.tsv

# 2. Download assemblies safely with automatic retries (laptop-friendly)
bash 02-download-genomes/laptop-low-bandwidth/fetch_assemblies.sh st8_ghana_accessions.tsv ./genomes

# 3. Reproduce StaphScope typing on your downloaded genomes
bash 03-reproduce-typing/saurus-staphscope/run_staphscope_beginner.sh ./genomes ./staphscope_out

# 4. Run downstream core-SNP phylogeny with Snippy + IQ-TREE (or submit via SLURM)
sbatch 05-hpc-slurm-templates/snippy_iqtree_array.slurm
Use code with caution.


🤝 Contributing & Requesting a Script

Need a SLURM template for your cluster, a specific downstream tool wrapper, or help running StaphScope on a tricky dataset?
• Users: Open an Issue with the [Script Request] label describing your OS/cluster and target ESKAPEE species.
• Contributors: Check out ARGUS-GUIDE for our beginner-friendly contributor handbook!

