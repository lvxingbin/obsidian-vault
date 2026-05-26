# Advanced Bar Chart Patterns

> **Note Type:** Script Abstraction / Visualization Pattern
> **Source:** `bar.ipynb`

---

## Thesis
Advanced bar charts in bioinformatics synthesize categorical data with statistical rigor, incorporating error metrics and significance markers to provide a complete analytical narrative beyond simple counts.

## Background & Context
Bar charts are essential for summarizing counts or averages across categorical groups. **Advanced Bar Charts** enhance this by adding standard deviation/error and P-value significance markers.

- **Use Cases:**
    - **Frequency Distribution:** Number of genes in different Transcription Factor (TF) families.
    - **Comparative Content Analysis:** Average chemical content (e.g., andrographolide) across treatment groups in *Andrographis paniculata* (CXL).
    - **Membership Analysis:** Distribution of motifs across different promoter regions.

## Atomic Breakdown
Statistical metrics (Mean, Std, P-value) are mapped to visual channels (Height, Error Bar, Text Annotation) to convey both central tendency and uncertainty.

## Components
- **Data Aggregator:** Calculates mean and standard deviation/error (e.g., `scipy.stats`, `pandas`).
- **Statistical Engine:** Performs T-tests or ANOVA to determine significance.
- **Visualization Engine:** Renders bars, error bars, and labels (e.g., `Altair`, `Seaborn`).

## Workflow
1. **Aggregation:** Compute mean and variance for each category.
2. **Significance Testing:** Compare treatment groups against a control.
3. **Layering:** Overlay base bars with error bars and significance stars.

## Implementation & Practice

### Core Logic: Statistical Aggregation
```python
import scipy.stats as ss

# Calculate mean and std
means = df.mean(axis=0)
stds = df.std(axis=0)

# T-test comparison with control (e.g., 'Dark' or 'WT')
t_stat, p_value = ss.ttest_ind(control_group, treatment_group)
```

### Visualization Pattern: Altair Layering
```python
# 1. Base Bar Chart
base = alt.Chart(data).mark_bar(width=30).encode(
    x='Group:N',
    y='Average:Q',
    color='Group:N'
)

# 2. Error Bars
error_bars = base.mark_errorbar(extent='stderr').encode(
    yError='Std-dev:Q'
)

# 3. Significance Stars
texts = alt.Chart(data).mark_text(dy=-10).encode(
    x='Group:N',
    y='y_position:Q', # Calculated as mean + std
    text='P-value_Stars:N'
)

chart = base + error_bars + texts
```

## Thought Connections
- **Significance Symbols:** Standardize P-value mapping (`***` < 0.001, `**` < 0.01, `*` < 0.05, `ns` >= 0.05).
- **Color Schemes:** Use qualitative schemes for independent categories; diverging for ordered conditions (e.g., light spectrum).
- **Publication Standards:** Times New Roman font, no grids, explicit group sorting (e.g., `sort=['Dark', 'White', 'Blue', 'Red', 'Far red']`).
