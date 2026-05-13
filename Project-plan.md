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
├── README                        # project presentation and discussion 
├── 1_Pre-processing-QC/          # FastQC reports (pre-trimming)
│   ├──  DNA_pre-processing_QC/   # Illumina DNA reads (R1+R2) FastQC reports, script and execution logs
│   └──  RNA_pre-processing_QC/   # Illumina RNA-Seq reads (R1+R2, for all 6 samples) FastQC reports, script and execution logs
├── 2_Trimming/                   # Trimmomatic scripts and logs (DNA and RNA)
│   ├──  scripts/                 # DNA and RNA Trimmomatic scripts
│   └──  logs/                    # DNA and RNA execution logs
├── 3_Post-processing-QC/         # FastQC reports (post-trimming)
│   ├──  DNA_post-processing_QC/  # FastQC reports for trimmed Illumina DNA reads (R1 + R2) + script
│   └──  RNA_post-processing_QC/  # FastQC reports for trimmed Illumina RNA-Seq reads (R1 + R2, for all 6 samples) + script
├── 4_Assembly/                   # De novo assembly (with evaluation)
│   ├──  ch3_assembly.sh          # De novo assembly script for Flye execution
│   └──  logs/                    # De novo assembly Flye execution logs
│   └──  assembly.fasta           # De novo assembly Flye output
│   └──  assembly-evaluation/     # De novo assembly Quast evaluation (including: script, log and reports in a dedicated folder)
├── 5_Polishing/                  # Pilon-polished assembly
├── 6_Masking/                    # RepeatMasker output
├── 7_Annotation/                 # BRAKER3 structural annotation
│   ├── rna_alignments/           # HISAT2 BAM files
│   ├── braker_output/            # predicted genes and proteins
│   └── functional/               # eggNOGmapper GO/KEGG results
├── 8_Assembly-evaluation/        # QUAST, BUSCO, Merqury reports
└── 9_DE-analysis/                # featureCounts counts + DESeq2 + rrvgo
│   ├── featureCounts/            # featureCounts counts
│   ├── DESeq2/                   # DESeq2
│   └── rrvgo/                    # rrvgo
```

## Pipeline
```mermaid
%%{init:{'flowchart': {'htmlLabels': true, 'nodeSpacing': 200, 'rankSpacing': 150, 'diagramMarginX': 100, 'diagramMarginY': 100, 'maxTextSize': 500}, 'fontSize': 12}}%%
flowchart TD

    %% ─── INPUT RAW DATA ───
    subgraph RAW [" "]
        ILL_R["Raw Illumina Paired End reads (genomics_chr3_data/chr3_illumina_R*.fastq.gz)"]
        ONT["Clean Nanopore reads (ONT) (genomics_chr3_data/chr3_clean_nanopore.fq.gz)"]
        RNA_RAW["Raw RNA-seq transcripts (20°C ctrl + 42°C heat x 3 samples)(transcriptomic_data/*.fastq.gz)"]
        KTAB["k-mer table Meryl (genomics_chr3_data/chr3_nanopore_15mers.ktab)"]
        HIC_R["Raw Hi-C reads (genomics_chr3_data/chr3_HIC_R.fastq.gz)"]
    end

    %% ─── STEP 1: PRE-PROCESSING + QUALITY CONTROL ───
    subgraph QC ["Pre-processing + Quality Control (~3-5h)"]
        direction TB
        F1A["Raw Illumina Paired End reads (illumina_R*.fastq.gz)"]
        F1B["Trimmed Illumina reads (Illumina_R*_trimmed_P.fq.gz  ← paired + ILL_R*_trimmed_U.fq.gz  ← unpaired), 1=forward, 2=reverse"]
        F1C["Clean Illumina reads (Illumina_R*_trimmed_P_fq.gz)"]
        F1D["Raw RNA reads (20°C ctrl + 42°C heat x 3 samples) (transcriptomic_data/*.fastq.gz)"]
        F1E["Trimmed RNAseq reads (transcriptomic_data/*_trimmed.fastq.gz)"]
        F1F["Clean RNAseq reads (*_clean.fq.gz)"]
    end

    %% ─── STEP 2: ASSEMBLY ───
    subgraph ASM["Assembly (~20–40h)"]
        direction TB
        F2B["Chromosome 3 assembly (assembly.fasta)"]
    end

    %% ─── STEP 3: POLISHING ───
    subgraph POL["Illumina Polishing (~6–8h)"]
        direction TB
        F3B["Polished DNA assembly (assembly_polished.fasta ← final + pilon.vcf ← corrected variants)"]
    end

    %% ─── STEP 4: DNA ASSEMBLY EVALUATION ───
    subgraph EVAL["Assembly Quality Assessment (~2h)"]
        direction TB
        F4A["QUAST reports (quast_report.html + quast_report.tsv)"]
        F4B["BUSCO summary and plot (short_summary_busco.txt + busco_figure.png + full_table_busco.tsv)"]
        F4C["QV accuracy & k-mer completeness (merqury.qv + merqury.completeness.stats + merqury.spectra-cn.png)"]
    end

%% ─── STEP 5: STRUCTURAL and FUNCTIONAL DNA ANNOTATION ───
    subgraph ANN["Structural and functional annotation (~20–40h)"]
        direction TB
        F5A["Soft-masked chr3 DNA assembly (assembly_masked.fasta)"]
        F5B["chr3 RNA-seq read alignments (rnaseq_vs_genome.sorted.bam + rnaseq_vs_genome.sorted.bam.bai)"]
        F5C["Predicted genes and proteins (braker.gff3: structural annotation+ augustus.hints.gtf+ braker.codingseq.fasta + braker.aa: predicted proteins)"]
        F5D["Functional annotation (GO_terms.tsv)"] 
        F5E["Coding sequence (braker.codingseq.fasta)"]
        F5F["Structural annotation (braker.gff3)"]
    end

%% ─── STEP 6: DIFFERENTIAL EXPRESSION ANALYSIS ───
    subgraph DE["Differential Expression Analysis (~10–15h)"]
        direction TB
        F6B["RNA aligned reads, 1 for each sample (ctrl_rep*.sorted.bam)"]
        F6C["Gene count matrix (counts_matrix.txt)"]
        F6D["Differentially expressed genes (DEGs_ctrl_vs_heat12h.tsv)"]
        F6E["GO enrichment treemaps and analysis (GO_enrichment_ctrl_vs_heat_UP.tsv + GO_enrichment_ctrl_vs_heat_DOWN.tsv + GO_treemap_UP.png + GO_treemap_DOWN.png + GO_similarity_matrix.tsv)"]
        F6F["Gene enrichment analysis interpretation for N. japonicum (Comparison with HSP, LEA, PPR genes + biological context)"]
    end
    


%% Connections
ILL_R -.->|"Pre-Trimming Quality Control (by FastQC)"| F1A
RNA_RAW -.->|"Pre-Trimming Quality Control (by FastQC)"| F1D
F1A -.->|"Trimming (by Trimmomatic)"| F1B
F1D -.->|"Trimming (by Trimmomatic)"| F1E
F1B -.->|"Post-Trimming Quality Control (by FastQC)"| F1C
F1E -.->|"Post-Trimming Quality Control (by FastQC)"| F1F

ONT -.->|"De novo DNA assembly ONT long reads (by Flye)"| F2B
F2B & F1C -.->|"Chr3 assembly with SNP and indel correction (by PILON, single round)"| F3B
F3B & KTAB -.->|"★ EXTRA QV score + completeness k-mer (by Merqury)"| F4C
F3B -.->|"Chr3 DNA repeats detection: TEs and LTRs (by RepeatMasker)"| F5A
F5A -.->|"Chr3 assembly completeness assessment (by BUSCO, dataset viridiplantae_odb10 with target ≥97%)"| F4B
F5A -.->|"Chr3 assembly quality assessment (by QUAST - statistics: N50, N90, L50, GC%, #contigs)"| F4A
F5A -.->|"Mapping RNA to genes (by HTSeq, FeaturesCount)"| F6C
F5A & F1F -.->|"RNA-seq mapping (by HiSAT2 + SAMtools), one for each read"| F5B
F5A & F5B -.->|"Ab initio gene prediction (by BRAKER3)"| F5C
F5C -.-> F5E & F5F
F5E -.->|"Functional annotation: GO, KEGG, COG (by EggNOGmapper)"| F5D
F5F & F5A -.->|"Quantitative RNA mapping (by hiSAT2 + SAMtools)"| F6B
F5F & F6B -.->|"Mapping RNA to genes (by FeaturesCount)"| F6C
F6C -.->|"Expression differences detection (by DESeq2)"| F6D
F6D & F5D -.->|"★ EXTRA GO enrichment analysis (by rrvgo (R))"| F6E
F6E & F5D -.->|"★ EXTRA Biological interpretation (vs known N. japonicum genes)"| F6F


%% ─── STYLES ───
    classDef raw    fill:#f8f9fa,stroke:#6c757d,color:#212529
    classDef qc     fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef asm    fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef pol    fill:#fef9c3,stroke:#eab308,color:#713f12
    classDef eval   fill:#ede9fe,stroke:#8b5cf6,color:#3b0764
    classDef ann    fill:#fee2e2,stroke:#ef4444,color:#7F1C1d
    classDef de     fill:#fed7aa,stroke:#fb923c,color:#7c2d12

    class ONT,ILL_R,ILL_R,HIC_R,HIC_R,KTAB,RNA_RAW raw
    class F1A,F1F,F1B,F1C,F1D,F1E qc
    class F2B asm
    class F3B pol
    class F4A,F4B,F4C eval
    class F5A,F5B,F5C,F5D,F5E,F5F ann
    class F6B,F6C,F6D,F6E,F6F de
```
---

## Legenda
**★ EXTRA** = extra analysis (if time permits)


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