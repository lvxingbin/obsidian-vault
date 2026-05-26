---
title: Venn Diagram Visualization Pattern
links: "[[Bioinformatics]]", "[[Visualization]]"
source_path: "C:\\Users\\LvXin\\Documents\\New folder\\data\\Pythonshell\\venn2.py"
type: Pattern
---

# Venn Diagram Visualization Pattern

## 🎯 Core Thesis
The Venn Diagram is used to visualize the overlap and uniqueness between different datasets, most commonly in bioinformatics for comparing lists of genes (e.g., DEGs from different treatments or developmental stages).

## 📚 Background & Context
- **Use Cases:** Identifying common target genes across multiple conditions, cross-validating results from different algorithms (e.g., DESeq2 vs. EdgeR).
- **Key Characteristics:** 
    - Pairwise or multi-way comparisons (ideal for 2-3 sets).
    - Proportional areas (optional).
    - Statistical focus on intersections.

## 🧱 Atomic Breakdown

### Core Data Structure
The fundamental logic relies on Python's `set` operations to calculate logical relationships between gene lists.

```python
# Set operations for Venn components
data_1 = set(gene_list_1)
data_2 = set(gene_list_2)

intersection = data_1.intersection(data_2) # Overlap
union = data_1.union(data_2)               # Total combined
only_in_1 = data_1 - data_2                # Unique to 1
only_in_2 = data_2 - data_1                # Unique to 2
```

### Library Implementation Pattern: `matplotlib_venn`
The `venn2` function is the standard for 2-way comparisons.

```python
from matplotlib_venn import venn2
import matplotlib.pyplot as plt

venn_result = venn2(
    subsets=(len(only_in_1), len(only_in_2), len(intersection)), 
    set_labels=(label_1, label_2)
)
plt.title("Comparison Title")
plt.show()
```

## 🧱 Implementation & Practice

### Batch Processing Pattern
When dealing with multiple pairwise comparisons, use a nested loop to iterate through combinations:

```python
for i in range(len(file_paths)-1):
    for j in range(i+1, len(file_paths)):
        # Load files, perform set math, plot and save
```

### Data Exporting
It is best practice to export the numeric counts and the actual gene IDs in the intersection to a CSV for downstream analysis.
- **CSV Columns:** Venn Name, Intersection Size, Union Size, Unique_1, Unique_2, Intersection_Genes.

## 🌐 Thought Connections
- **Scaling:** For more than 3 sets, transition to [[UpSet-Plot-Pattern]] for better readability.
- **Publication:** Use `dpi=300` and `bbox_inches='tight'` when saving plots.
