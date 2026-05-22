## Introduction
Niphotrichum japonicum is a moss belonging to the Grimmiaceae family, known for its characteristic ability to survive extreme heat and drought. This project aims to explore the genetic mechanisms behind N. japonicum's thermal resilience, providing resources for further investigations into heat responses to global warming in land plants. Specifically, the study endeavors to assemble and annotate the genome of chromosome 3 of N. japonicum and then analyze differential gene expression in response to thermal stress

## Dataset
The N. japonicum genome (chr3) will be assembled using:
* Nanopore DNA long reads (pre-cleaned) for de novo assembly
* Illumina DNA short reads (paired-end) for polishing and quality control
* Illumina RNA-Seq from two conditions: 20°C (control) vs. 42°C (heat stress) for differential gene expression analysis (from 3 different samples)
* Meryl k-mer table for additional accuracy assessments (extra analysis)

## Data Management
The data is stored in the directory _/proj/uppmax2026-1-61/nobackup/tede0387/_, on a shared filesystem accessible from all cluster nodes and persistent across different sessions. The raw input data (e.g. DNA Illumina reads, RNA-Seq Illumina reads, Nanopore reads) are located in the _/proj/uppmax2026-1-61/Genome_Analysis/2_Zhou_2023/reads/_ dedicated directory, where they are divided into two sub-directories (i.e. _genomic-data/_ and _transcriptomic-data/_), depending on their origin. 
The project follows a directory structure where each folder has an ordinal and unique starting number that indicates the analysis-specific step.
Moreover, each directory contains a README for additional information, the submission script (_*.sh_) used to run the corresponding task, the respective log files (i.e. _*.err_, _*.out_) and finally the significant output generated at the end of the job. 

In this project, the file organization structure is:

```
Genome-Analysis-project/
├── README                        # Project presentation, pipeline overview and discussion 
│
├── 01_Pre-processing-QC/         # FastQC reports (pre-trimming)
│   ├──  DNA_pre-processing_QC/   # Illumina DNA reads (R1+R2) FastQC reports, script and execution logs
│   └──  RNA_pre-processing_QC/   # Illumina RNA-Seq reads (R1+R2, for all 6 samples) FastQC reports, script and execution logs
│
├── 02_Trimming/                  # Trimmomatic scripts and logs (DNA and RNA)
│   ├──  scripts/                 # DNA and RNA Trimmomatic scripts
│   └──  logs/                    # DNA and RNA execution logs
│
├── 03_Post-processing-QC/        # FastQC reports (post-trimming)
│   ├──  DNA_post-processing_QC/  # FastQC reports for trimmed Illumina DNA reads (R1 + R2) + script
│   └──  RNA_post-processing_QC/  # FastQC reports for trimmed Illumina RNA-Seq reads (R1 + R2, for all 6 samples) + script
│
├── 04_Assembly/                  # De novo assembly (with evaluation)
│   ├──  ch3_assembly.sh          # Flye assembly script
│   └──  logs/                    # Flye assembly logs
│   └──  assembly.fasta           # Flye assembly outputs
│   └──  assembly_graph.gfa       # Flye assembly graph
│   └──  assembly-evaluation/     # Quast evaluation (including: script, log and reports/)
│
├── 05_Polishing/                          # Pilon-polished assembly
│   ├──  local_pilon.sh                    # Local Pilon script
│   ├──  slurm_pilon.sh                    # SLURM Pilon script
│   └──  polished_assembly.fasta           # Pilon output
│   └──  polished-assembly-evaluation/     # Busco and Quast evaluation (including: script, log and reports in a dedicated folder)
│   │   ├── busco/                         # BUSCO script, log and summary report
│   │   └── quast/                         # QUAST script, log and reports/
│
├── 06_Masking/                            # Repeat identification and masking
│   ├──  1_repeatModeler/                  # RepeatModeler scripts, log and repeat families (.fa)
│   └──  2_repeatMasker/                   # RepeatMasker scripts and output (.out, .tbl)
│   └──  masked-assembly-evaluation/       # Busco evaluation (including: script and reports)
│
├── 07_RNA-Mapping/                        # HISAT2 RNA-Seq Mapping onto the assembly
│   ├── hisat2.sh                          # HISAT2 local script
│   ├── slurm-hisat2.sh                    # HISAT2 SLURM script
│   ├── multiqc_report.html                # MultiQC alignment summary
│   ├── logs/                              # Per-sample HISAT2 alignment logs (3 Control + 3 Heat)
│
├── 08_Structural-Annotation/              # Gene prediction with BRAKER3
│   ├── braker/                            # BRAKER3 script, outputs (GTF, AA, coding seqs) and error logs
│   ├── busco-evaluation/                  # BUSCO on BRAKER proteins and transcripts
│   │   ├── busco_braker-proteins/         # Script and summary report
│   │   └── busco_braker-transcripts/      # Script and summary report
│   └── logs/                              # BRAKER and BUSCO execution logs
│
├── 09_Functional-Annotation/             # EggNOG-mapper functional annotation
│   ├── eggnog.sh                         # EggNOG-mapper script
│   ├── eggnog/                           # EggNOG outputs (annotations, hits, pfam, seed_orthologs)
│   └── logs/                             # EggNOG execution logs
│
├── 10_Gene-Quantification/                # Read counting with featureCounts
│   ├── featureCounts.sh                   # featureCounts script
│   ├── featureCounts/                     # counts.txt and counts.txt.summary
│   └── featureCounts_5242381.err          # Execution log
│
├── 11_Differential-Expression/           # DESeq2 differential expression analysis
│   ├── scripts/                          # deseq2_analysis.R + deseq_analysis.sh
│   ├── DEseq2/                           # Results: all genes + significant genes (.csv)
│   ├── plots/                            # PCA, MA, volcano and heatmap (top 30) plots (.pdf)
│   └── logs/                             # DESeq2 execution logs
│
├── 12_GO-Enrichment/                     # GO enrichment analysis with rrvgo
│   ├── go_enrichment_analysis.R          # GO enrichment R script
│   ├── results/                          # All and significant GO terms (.csv)
│   ├── plots/                            # GO scatterplot and treemap (.pdf)
│   ├── logs/                             # GO enrichment execution log
│
├── 13_Merqury/                           # Assembly quality evaluation with Merqury
│   ├── scripts/                          # merqury_k17.sh and merqury_k21.sh
│   ├── results/
│   │   ├── k17/                          # Completeness stats, QV score and spectra plots
│   │   └── k21/                          # Completeness stats, QV score and spectra plots
│   ├── logs/                             # k17 and k21 execution logs
│
└── 14_Data-Visualization/                 # Additional R visualization scripts for the presentation
    ├── annotation-summary.R               # Annotation summary plot
    ├── deseq2_dispersion-plot.R           # DESeq2 dispersion plot
    ├── fastqc_aggregate.R                 # Aggregated FastQC visualization
    ├── ideogram_gene-density.R            # Gene density ideogram
    ├── repeat-masker.R                    # RepeatMasker visualization
```

## Pipeline
```mermaid
flowchart TD
    %% ---- Inputs ----
    DNA[DNA Illumina reads]
    RNA[RNA Illumina reads]
    NANO[DNA Nanopore reads]

    %% ---- QC + trimming on Illumina reads ----
    DNA -->|FastQC| QC1[Quality control]
    RNA -->|FastQC| QC1
    QC1 -->|Trimmomatic| TRIM[Trimming]
    TRIM -->|FastQC| QC2[Post-trimming QC]

    %% ---- Assembly path ----
    NANO -->|Flye| FLYE[De novo assembly]
    FLYE -->|assembly| PILON[Polishing]
    QC2 -->|_Raw DNA reads_| PILON
    PILON -->|Pilon| ASM[Polished assembly]

    %% ---- Assembly evaluation + masking ----
    ASM -->|QUAST · BUSCO · ★Merqury| EVAL[Assembly QC]
    ASM -->|RepeatModeler + RepeatMasker| MASK[Masked assembly]

    %% ---- RNA mapping + annotation ----
    QC2 -->|_Raw RNA reads_| MAP
    MASK -->|reference chromosome| MAP[RNA mapping]
    MAP -->|HISAT2 + SAMtools| BAM[Aligned reads]

    BAM -->|BRAKER3| STRUCT[Structural annotation]
    STRUCT -->|EggNOG-mapper| FUNC[Functional annotation]

    %% ---- Expression analysis ----
    BAM -->|featureCounts| COUNT[Gene quantification]
    COUNT -->|DESeq2| DE[Differential expression]
    DE -->|★GO enrichment| GO[GO enrichment]

    %% ---- Styling ----
    style DNA fill:#E8F0E3,stroke:#2C5F2D
    style RNA fill:#E8F0E3,stroke:#2C5F2D
    style NANO fill:#E8F0E3,stroke:#2C5F2D
```
## Legenda
**★ EXTRA** = extra analysis

## Note on RNA-Seq strategy
In this approach, cleaned RNA-Seq reads were mapped directly to the assembled genome using **HiSAT2** (and **SAMTools**), followed by gene prediction refinement via **BRAKER3** and expression quantification via **FeatureCounts**. This method, unlike de novo transcriptome assembly performed by the software **Trinity**, allows for a more accurate gene model annotation and avoids producing redundant or fragmented transcripts due to the lack of a genomic context

## Estimated running time for analyses (with critical steps)
**Legenda** 🟢 Not critical · 🟡 Medium · 🔴 Critical

| Step | Software | Estimated time | Cores | Critical |
|------|----------|----------------|-------|----------|
| Quality control (pre-trimming) | FastQC | ~10 min per dataset | 1 | 🟢 |
| DNA short reads trimming | Trimmomatic | ~1h per file | 1 | 🟢 |
| RNA-seq short reads trimming (6 samples) | Trimmomatic | ~1h per file (~6h total) | 1 | 🟡 |
| Quality control (post-trimming) | FastQC | ~10 min per dataset | 1 | 🟢 |
| De novo chromosome assembly | Flye | ~48h | 1 | 🔴 |
| Assembly polishing | Pilon | ~24h (incl. read mapping) | 2 | 🔴 |
| Assembly quality assessment | QUAST | <15 min | 1 | 🟢 |
| Assembly completeness | BUSCO | variable | 1 | 🟡 |
| k-mer accuracy (extra) | Merqury | variable | 1 | 🟢 |
| Repeat masking | RepeatMasker    | ~8h | 2 | 🟡 |
| RNA-seq mapping to genome | HISAT2 + SAMtools | ~20 min | 16 | 🟢 |
| Ab initio gene prediction | BRAKER3 | ~32h (~24h RNA mapping + ~8h prediction) | 1 | 🔴 |
| Functional annotation | eggNOGmapper | ~18h | 1 | 🟡 |
| Read counting | featureCounts | ~12h (6 samples) | 1 | 🟡 |
| Differential expression | DESeq2 (R) | few minutes | — | 🟢 |
| GO enrichment analysis (extra) | rrvgo (R) | few minutes | — | 🟢 |


The most critical steps are represented by **Flye** (~48h), **Pilon** (~24h) and **BRAKER3** (~32h), which must run sequentially: a possible failure in such steps could potentially affect all the downstream analyses


## Timeline (with checkpoints)
| Day  | Hours| Analysis                  | Reservation code    |
|------|------|---------------------------|---------------------|
| 27/3 | 2    | Compulsory Seminar        | -                   |
| 8/4  | 4    | Compulsory GitHub         | -                   |
| 10/4 | 4    | Project plan              | uppmax2026-1-61_1   |
| 15/4 | 4    | Genome Assembly           | uppmax2026-1-61_2   |
| 16/4 | 4    | Compulsory Genome Assembly| uppmax2026-1-61_3   |
| 21/4 | 4    | Genome Polishing          | uppmax2026-1-61_4   |
| 24/4 | 4    | Genome Masking            | uppmax2026-1-61_5   |
| 28/4 | 4    | Compulsory Annotation     | uppmax2026-1-61_6   |
| 5/5  | 4    | Annotation                | uppmax2026-1-61_7   |
| 8/5  | 4    | -                         | uppmax2026-1-61_8   |
| 11/5 | 4    | Compulsory RNA mapping    | uppmax2026-1-61_9   |
| 13/5 | 4    | Read counting             | uppmax2026-1-61_10  |
| 19/5 | 4    | Compulsory DE analysis    | uppmax2026-1-61_11  |
| 22/5 | 4    | Wiki                      | uppmax2026-1-61_12  |
| 26/5 | 7    | Project presentations     |  -                  |