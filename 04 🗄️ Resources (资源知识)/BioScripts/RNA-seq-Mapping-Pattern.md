---
title: RNA-seq Mapping & Processing Pattern
links: "[[RNA-seq]]", "[[HISAT2]]", "[[Snakemake]]"
source_path: "C:\\Users\\LvXin\\Documents\\New folder\\data\\Pipeline\\RNA\\RNA.py"
type: Pattern
---

# RNA-seq Mapping & Processing Pattern

## 🎯 Core Thesis
This process implements a robust RNA-seq alignment workflow, leveraging HISAT2's splice-aware alignment capabilities and Snakemake's automation management to efficiently convert raw sequencing data into high-quality BAM files.

## 📚 Background & Context
RNA-seq is core to transcriptomics research. This script addresses the most time-consuming alignment part of transcriptomic analysis, integrating `Trim Galore` for adapter trimming and `HISAT2` for splice-aware alignment, laying the foundation for downstream differential expression analysis (DESeq2/Cufflinks).

## 🧱 Atomic Breakdown

```mermaid
graph TD
    A[Raw PE FASTQ] --> B[trim_galore: QC & Trimming]
    B --> C[hisat2_align: Splice-Aware Alignment]
    C --> D[samtools_view_filter: Quality Filtering]
    D --> E[samtools_sort: Coordinate Sorting]
    E --> F[samtools_index: Index Generation]
```

1. **Precise Trimming**: `trim_galore` uses `--paired` mode to process paired-end data, removing low-quality bases and adapter contamination.
2. **Efficient Alignment**: `HISAT2` is currently the mainstream splice-aware alignment tool; the script achieves parameterized execution by configuring `config`.
3. **Stringent Filtering**: Uses `samtools view -F 256` (filter secondary alignments) and `-q 30` (high mapping quality) to ensure the accuracy of subsequent quantitative analysis.

## 🧱 Implementation & Practice
- **Dynamic Path Management**: The script uses helper functions like `get_fastq_path` to dynamically generate file paths, greatly enhancing the workflow's adaptability to different directory structures.
- **Configuration-Driven**: Almost all key parameters (e.g., number of cores, filtering flags, alignment index paths) are defined in an external `config.yaml`, achieving decoupling of code and configuration.
- **Intermediate File Management**: Uses `temp()` to mark SAM files, ensuring only the compressed BAM format is retained after analysis is complete.

## 🌐 Thought Connections
- **Improvement Directions**: `featureCounts` or `StringTie` can be integrated at the end of the workflow for direct gene quantification.
- **Performance Optimization**: HISAT2 has certain memory requirements; reasonable `threads` configuration is needed during large-scale sample processing to balance speed and resource consumption.
