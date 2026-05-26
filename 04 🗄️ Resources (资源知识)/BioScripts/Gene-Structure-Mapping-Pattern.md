# Gene Structure & Cis-Element Mapping Pattern

> **Note Type:** Script Abstraction / Visualization Pattern
> **Source:** `cir_plot.ipynb`

---

## Thesis
Visualizing cis-regulatory element (CRE) distribution within promoter or gene regions enables structural insights into transcriptional regulation by mapping sequence motifs onto linear genomic coordinates.

## Background & Context
In genomics and promoter analysis, mapping motifs (e.g., Dof binding sites, TATA-box) helps understand how transcription factor binding sites are organized spatially.

- **Use Cases:** Promoter architecture analysis, comparing motif distribution across orthologous genes, summarizing binding sites in *Andrographis paniculata* (CXL).
- **Key Characteristics:** 
    - Linear X-axis (Genomic position).
    - Faceted Y-axis (Different genes/promoters).
    - Color-coded rectangular blocks representing motifs.
    - Awareness of strand orientation (+/-).

## Atomic Breakdown
Structural mapping decomposes sequence data into precise start/end coordinates, element types, and strand orientations to generate relative positional map representations.

## Components
- **Genomic Coordinate System:** X-axis representing distance from the Transcription Start Site (TSS).
- **Element Blocks:** Rectangles (`mark_rect` or `patches`) representing motif occupancy.
- **Strand Markers:** Offsets or colors distinguishing between plus and minus strands.

## Workflow
1. **Input Parsing:** Load motif search results (e.g., PlantCARE output) containing `GeneID`, `Type`, `Start`, `Width`, and `Strand`.
2. **Coordinate Calculation:** Compute `end` position as `start + width - 1`.
3. **Layering:** Map element types to colors and render blocks across faceted gene tracks.

## Implementation & Practice

### Core Data Structure
Tab-delimited input with calculated coordinates.

```python
# Position calculation
df["end"] = df["start"] + df["width"] - 1

# Strand offset for visualization (optional)
chart_data['y'] = chart_data['strand'].apply(lambda x: 0.8 if x == 1 else 0.2)
chart_data['y2'] = chart_data['y'] + 0.4
```

### Visualization Patterns
- **Altair Faceting:** `mark_rect()` with `x='start'` and `x2='end'`. Use `.facet(column='gene_id:N')`.
- **Matplotlib Patches:** Iterate through gene data and add `plt.Rectangle` patches to subplots.

## Thought Connections
- **Color Mapping:** Use qualitative colormaps (e.g., `tab20`) for distinct element types.
- **Legend Management:** Use a shared legend across facets for consistency.
- **Exporting:** Save as `.svg` to preserve fine details of small motifs.
