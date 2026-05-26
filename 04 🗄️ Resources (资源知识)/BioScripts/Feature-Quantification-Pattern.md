---
title: Feature Quantification Pattern
links: [[Bioinformatics]], [[RNA-seq]], [[ATAC-seq]]
source_path: "C:\\Users\\LvXin\\Documents\\New folder\\data\\Pythonshell\\featurecount.sh"
type: Pattern
---
# Feature Quantification Pattern

## Thesis
This pattern transforms genomic coordinates (BED/Peak) into countable quantitative features (Count Matrix), bridging the gap between spatial distribution and numerical analysis.

## Background & Context
- **Problem Solved**: Peak calling generates genomic intervals (BED), while differential analysis (e.g., DESeq2) requires abundance count matrices between samples. This pattern addresses how to simulate non-transcriptional regions (e.g., ATAC-seq Peaks) as "genes" for quantification.

## Atomic Breakdown
The process involves converting interval data into a standardized annotation format (GTF) to enable count extraction from alignment files.

## Components
- **BED Peaks**: The genomic regions of interest.
- **awk (Converter)**: Used to reformat BED into a minimal GTF.
- **featureCounts**: The quantification engine from the Subread package.

## Workflow
```mermaid
graph TD
    BED[BED Peaks] --> AWK[awk: BED to GTF]
    AWK --> FC[featureCounts -p]
    FC --> Counts[Count Matrix]
```

## Implementation & Practice
- **Minimal GTF Conversion**: Uses `awk` to format BED (Chr, Start, End) into GTF. Crucially, it assigns a unique `gene_id` and `transcript_id` to each peak and defines the entire peak as an `exon`.
- **featureCounts Quantification**:
    - `-p`: Specifies paired-end sequencing.
    - `-a`: Input the converted GTF file.
    - `-o`: Output the resulting count matrix.

## Thought Connections
- **Multi-omics Integration**: This method is equally applicable to ChIP-seq quantification.
- **Downstream Analysis**: The generated matrix serves as direct input for [[Differential-Expression-Analysis]] (e.g., DESeq2/EdgeR).
- **Caution**: For overlapping peaks, it is best to merge them before quantification to avoid redundant counting.
