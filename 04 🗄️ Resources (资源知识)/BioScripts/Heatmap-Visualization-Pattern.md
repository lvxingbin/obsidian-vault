# Heatmap Visualization Pattern

> **Note Type:** Script Abstraction / Visualization Pattern
> **Source:** `heatmap.ipynb`

---

## Thesis
Heatmap visualizations are fundamental for exploring high-dimensional expression data, enabling rapid identification of trends, gene clusters, and sample similarities through intensity-coded matrices.

## Background & Context
Used for visualizing expression intensity (e.g., RNA-seq FPKM/TPM) across various samples or treatment conditions.

- **Use Cases:** Differential expression overview, pathway-level expression trends, sample correlation matrices in *Andrographis paniculata* (CXL).
- **Key Characteristics:** 
    - 2D grid representation (Genes vs. Samples/Conditions).
    - Color scales (sequential for absolute values, diverging for log-fold changes).
    - Hierarchical clustering (optional but common).

## Atomic Breakdown
Heatmaps reduce complex numerical matrices into color-coded spatial grids, often incorporating sorting or clustering logic to reveal biological structure.

## Components
- **Color Scale:** Maps numerical range to a color gradient (e.g., Red-Blue for log2-fold change).
- **Coordinate System:** X-axis for samples/timepoints and Y-axis for genes/features.
- **Sorting Logic:** Mechanisms to group genes by pathway, expression level, or module identity.

## Workflow
1. **Data Prep:** Load wide-format expression data (Rows = Genes, Columns = Samples).
2. **Transformation:** Melt data into long-format if using declarative libraries like Altair.
3. **Rendering:** Map values to color intensity and apply custom axis sorting to reflect experimental design.

## Implementation & Practice

### Data Transformation
```python
# Wide to Long transformation
df_melted = df.melt(id_vars=['tracking_id'], var_name='Group', value_name='value')
```

### Visualization Patterns
- **Altair (Declarative):** `mark_rect()` with `alt.X('Group:O')` and `alt.Y('tracking_id:N')`. Use `EncodingSortField` for hierarchical or pathway-based sorting.
- **Seaborn (Static):** `sns.heatmap()` for quick matrix overviews with built-in clustering support.

## Thought Connections
- **Sorting Hierarchy:** Group genes by biological category (e.g., MVA vs. MEP pathways) using auxiliary mapping columns.
- **Typography:** Ensure publication-ready fonts (e.g., Times New Roman) and axis label sizing.
- **Exporting:** Save as `.svg` to maintain resolution for large matrices.
