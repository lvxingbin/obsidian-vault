---
title: ATAC-seq Pipeline Pattern
links: "[[ATAC-seq]]", "[[MACS3]]", "[[Bioinformatics]]"
source_path: "C:\\Users\\LvXin\\Documents\\New folder\\data\\Pythonshell\\atac-seq_pipline.sh"
type: Pattern
---

# ATAC-seq Pipeline Pattern

## 🎯 Core Thesis
This script implements a complete ATAC-seq processing workflow from raw sequencing data to peak calling and downstream visualization analysis. The focus is on obtaining high-quality open chromatin regions through strict quality control, alignment filtering, and duplicate removal.

## 📚 Background & Context
ATAC-seq (Assay for Transposase-Accessible Chromatin using sequencing) is used to study chromatin accessibility. This script addresses the automation of ATAC-seq data analysis on the *Isatis indigotica* genome, integrating alignment, Peak Calling (MACS3), multi-sample correlation analysis, and signal coverage calculation.

## 🧱 Atomic Breakdown

```mermaid
graph TD
    A[Raw FASTQ] --> B[Trim Galore: QC & Adapter Trimming]
    B --> C[Bowtie2: Genomic Alignment]
    C --> D[Samtools: Filtering, Sorting, Deduplication]
    D --> E[MACS3: Peak Calling]
    E --> F[IDR: Consistency Assessment]
    F --> G[Homer/AnnotatePeaks: Functional Annotation]
    D --> H[Deeptools: BigWig Signal Generation]
    H --> I[Plotting: Correlation, Heatmap, TSS Profile]
```

1. **Preprocessing**: Use `trim_galore` to process paired-end data.
2. **Alignment**: `bowtie2 -X 1000` allows for larger insertion fragments, suitable for ATAC-seq characteristics.
3. **Filtering**: `samtools view -q 30` filters low-quality alignments, and `markdup` removes PCR duplicates.
4. **Peak Calling**: `macs3 callpeak` uses `--shift 100 --extsize 200` to handle Tn5 transposase cleavage site displacement.
5. **Downstream Analysis**: Includes IDR assessment, HOMER annotation, and Deeptools visualization.

## 🧱 Implementation & Practice
- **Tn5 Shift Handling**: MACS3 parameters `--nomodel --shift 100 --extsize 200` are standard practice for ATAC-seq to center reads on actual transposition events.
- **Normalization**: Use `bamCoverage --normalizeUsing RPKM` to generate BigWig files for easier cross-sample comparison.
- **Correlation Analysis**: Assess biological replicate consistency via `multiBigwigSummary` and `plotCorrelation`.

## 🌐 Thought Connections
- **Improvements**: Could introduce `Preseq` to assess library complexity or use `Atacqc` to automatically generate QC reports.
- **Comparison**: Compared to ChIP-seq, ATAC-seq emphasizes fragment size distribution analysis (nucleosome distribution patterns).
