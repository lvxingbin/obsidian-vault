---
title: CXL RNA-seq Expression Pipeline
links: [[RNA-seq]], [[Transcriptomics]]
source_path: "C:\\Users\\LvXin\\Documents\\New folder\\data\\Pythonshell\\CXLRNAseq.sh"
type: Pattern/Protocol
---
# CXL RNA-seq Expression Pipeline

## Thesis
A robust preprocessing workflow based on HISAT2 and Samtools for RNA-seq expression analysis, supporting multi-sample parallel processing for *Andrographis paniculata* (CXL).

## Background & Context
- **Problem Solved**: Rapid alignment and sorting of transcriptome data specifically for the CXL project.

## Atomic Breakdown
The pipeline decomposes raw sequencing data into filtered, aligned, and sorted BAM files ready for downstream quantification.

## Components
- **Trim_galore**: Preprocessing tool used to remove adapters and low-quality bases.
- **HISAT2**: Splice-aware aligner optimized for transcriptomes.
- **Samtools**: A suite of tools for processing SAM/BAM files (viewing, sorting, etc.).

## Workflow
```mermaid
graph LR
    RawData --> Trim[Trim_galore Preprocessing]
    Trim --> Hisat2[HISAT2 Alignment]
    Hisat2 --> View[Samtools View/Filter]
    View --> Sort[Samtools Sort]
    Sort --> BAM[Ready for Quantification]
```

## Implementation & Practice
- **DTA-Cufflinks**: HISAT2 utilizes the `--dta-cufflinks` parameter, indicating the pipeline may connect to Cufflinks or StringTie for assembly/quantification.
- **Parameter Selection**: 
    - `trim_galore`: `-j 10/20` (multi-threading), `--illumina`, `--gzip`, `--paired`.
    - `hisat2`: `-p 10` (multi-threading), `-x` (reference genome index), `-1/-2` (paired-end data).
    - `samtools view`: `-F 4` (filter unmapped reads), `-q 10` (filter low-quality alignments).
- **Automation**: The script includes a `for` loop structure to support batch processing of multiple samples.
- **Index Building**: Commands for `hisat2-build` and `bowtie2-build` are included to construct reference genome indices.

## Thought Connections
- **Optimization**: Modern workflows may prefer STAR or pseudo-aligners like Salmon/Kallisto for increased speed.
- **Reference Genomes**: The script references `Gmax_508_v4.0` (Soybean) and `CXL` (Specific *Andrographis paniculata* genome), demonstrating versatility across species.
