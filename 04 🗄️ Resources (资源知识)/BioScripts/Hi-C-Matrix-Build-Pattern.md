---
title: Hi-C Contact Matrix Construction Pattern
links: "[[Hi-C]]", "[[Snakemake]]", "[[HiCExplorer]]"
source_path: "C:\\Users\\LvXin\\Documents\\New folder\\data\\Pipeline\\HiC\\Hic.py"
type: Pattern
---

# Hi-C Contact Matrix Construction Pattern

## 🎯 Core Thesis
This workflow is designed to automate the construction of Hi-C contact matrices using Snakemake, covering key steps from raw read alignment to the generation of multi-scale 3D genomic interaction matrices.

## 📚 Background & Context
Hi-C technology is used to capture the 3D spatial structure of DNA on a genome-wide scale. This script integrates `Bowtie2` for sequence alignment and `HiCExplorer` for matrix construction, solving the complexity issues involved in processing large-scale interaction data.

## 🧱 Atomic Breakdown

```mermaid
graph TD
    A[Raw PE FASTQ] --> B[trim: Quality Trimming]
    B --> C[align: Bowtie2 Alignment]
    C --> D[sort & index: BAM Processing]
    D --> E[build_matrix: HiCExplorer Matrix Construction]
    E --> F[Output: .h5 Format Matrix]
```

1. **Preprocessing**: Uses `trim_galore --quality 20` to ensure read quality.
2. **Alignment Requirements**: Hi-C data alignment requires special handling (typically separate alignment of paired ends or integrated alignment); this script uses standard `Bowtie2` alignment followed by downstream tools to process interactions.
3. **Matrix Construction**: `hicBuildMatrix` is the core step, generating heatmap data by specifying `binSize` (resolution) and `restrictionSequence` (restriction enzyme recognition sequence).

## 🧱 Implementation & Practice
- **Resolution Control**: The `bin_size` parameter determines the granularity of the 3D structures (e.g., 10kb, 40kb).
- **Restriction Site Filtering**: `restriction_seq` (e.g., GATC) is used to accurately identify valid interaction fragments and filter out invalid connections.
- **Quality Filtering**: `minMappingQuality 30` ensures that only high-confidence alignments are used to construct the spatial model.

## 🌐 Thought Connections
- **Improvements**: The current script only builds the raw matrix; subsequent steps should include `hicNormalize` (normalization) and `hicFindTADs` (structural identification).
- **Storage Considerations**: Hi-C matrix files (.h5 or .cool) can be very large, requiring careful management of storage and memory resources.
