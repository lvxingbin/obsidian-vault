# Co-expression Line Chart Pattern

> **Note Type:** Script Abstraction / Visualization Pattern
> **Source:** `curved_line_chart.ipynb`

---

## Thesis
Co-expression line charts provide a high-resolution visual validation of gene expression correlations, layering specific target genes (foreground) against their broader co-expression module (background) to identify trends and outliers.

## Background & Context
Used to visualize temporal or conditional expression trends of specific genes against a background of correlated genes. It visually confirms Pearson Correlation Coefficient (PCC) results.

- **Use Cases:** Validating co-expression modules, visualizing gene family expression trends across light qualities (Dark, Light, Blue, Red, Far-red), identifying regulatory outliers in *Andrographis paniculata* (CXL).

## Atomic Breakdown
Visual contrast between foreground (high opacity, specific color, markers) and background (low opacity, neutral color) is used to emphasize shared regulatory patterns.

## Components
- **Foreground:** Target genes highlighted to show the main trend.
- **Background:** Correlated genes showing module variability.
- **X-axis:** Categorical experimental conditions or time points.

## Workflow
1. **Partitioning:** Separate genes into target and background sets based on correlation or membership.
2. **Background Plotting:** Render background lines with low alpha.
3. **Foreground Plotting:** Render target lines with high prominence and markers.

## Implementation & Practice

### Core Data Structure
Wide-format table where rows represent genes and columns represent experimental conditions.

### Visualization Pattern: Matplotlib Iteration
```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

# 1. Plot Background (Gray, Transparent)
for _, row in background_df.iterrows():
    ax.plot(row[conditions], color='gray', alpha=0.3)

# 2. Plot Foreground (Red, Opaque, with Markers)
for _, row in foreground_df.iterrows():
    ax.plot(row[conditions], marker='o', color='red', linewidth=2, label=row['Gene_id'])

# 3. Finalize plot
ax.set_xticks(range(len(conditions)))
ax.set_xticklabels(conditions)
ax.legend()
```

## Thought Connections
- **Visual Hierarchy:** Use `alpha` for background and `linewidth`/markers for foreground to ensure the foreground genes are prominent.
- **Typography:** Italicize gene names in legends; use Times New Roman.
- **Publication Quality:** Export as SVG; use `tight_layout()` or `bbox_inches='tight'` to ensure labels are not cropped.
