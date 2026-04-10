# Matplotlib

A comprehensive learning repository for Matplotlib, Python's foundational plotting library. This collection covers visualization techniques from basic plots to advanced customization, providing the skills needed for effective data visualization.

## Repository Structure

```
Matplotlib/
├── Matplotlib.ipynb                    # Core concepts and basics
├── Matplotlib practice.ipynb           # Hands-on exercises
├── Advanced Matplotlib.ipynb           # Advanced techniques
├── Notes/                              # Detailed topic notes
│   ├── 1) Line plot.ipynb
│   ├── 2) Bar plot.ipynb
│   ├── 3) Histogram.ipynb
│   ├── 4) Pie chart.ipynb
│   ├── 5) Scatter plot.ipynb
│   ├── 6) Sub plot.ipynb
│   ├── 7) Save figure.ipynb
│   ├── Matplotlib (1) (2).pdf
│   └── Matplotlib , seaborn .docx.pdf
├── Cheat Sheet.png                     # Quick reference
└── Sample .CSV Data Files/             # Practice datasets
```

## Curriculum Overview

### Main Notebooks

| Notebook | Content |
|----------|---------|
| `Matplotlib.ipynb` | Fundamentals, basic plots, customization |
| `Matplotlib practice.ipynb` | Practice exercises with datasets |
| `Advanced Matplotlib.ipynb` | Complex visualizations, styling |

### Notes Directory

Each note focuses on a specific plot type with detailed examples:

| Note | Plot Type |
|------|-----------|
| `1) Line plot.ipynb` | Line charts, time series |
| `2) Bar plot.ipynb` | Bar charts, grouped bars |
| `3) Histogram.ipynb` | Distribution visualization |
| `4) Pie chart.ipynb` | Part-to-whole relationships |
| `5) Scatter plot.ipynb` | Correlation visualization |
| `6) Sub plot.ipynb` | Multiple plots in one figure |
| `7) Save figure.ipynb` | Exporting visualizations |

## Core Concepts

### Basic Plotting

```python
import matplotlib.pyplot as plt
import numpy as np

# Simple line plot
x = np.linspace(0, 10, 100)
y = np.sin(x)

plt.figure(figsize=(10, 6))
plt.plot(x, y)
plt.title('Sine Wave')
plt.xlabel('X axis')
plt.ylabel('Y axis')
plt.show()
```

### Plot Types

#### Line Plot
```python
plt.plot(x, y, color='blue', linestyle='-', linewidth=2, marker='o')
plt.legend(['Data'])
```

#### Bar Plot
```python
categories = ['A', 'B', 'C', 'D']
values = [25, 40, 30, 55]

plt.bar(categories, values, color='steelblue')
plt.title('Bar Chart')
```

#### Histogram
```python
data = np.random.randn(1000)

plt.hist(data, bins=30, edgecolor='black', alpha=0.7)
plt.title('Distribution')
```

#### Scatter Plot
```python
x = np.random.randn(100)
y = x + np.random.randn(100) * 0.5

plt.scatter(x, y, c='red', alpha=0.6, s=50)
plt.title('Scatter Plot')
```

#### Pie Chart
```python
sizes = [35, 30, 20, 15]
labels = ['Python', 'JavaScript', 'Java', 'Other']

plt.pie(sizes, labels=labels, autopct='%1.1f%%', startangle=90)
```

### Subplots

```python
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

axes[0, 0].plot(x, y)
axes[0, 0].set_title('Line Plot')

axes[0, 1].bar(categories, values)
axes[0, 1].set_title('Bar Plot')

axes[1, 0].hist(data, bins=30)
axes[1, 0].set_title('Histogram')

axes[1, 1].scatter(x[:50], y[:50])
axes[1, 1].set_title('Scatter Plot')

plt.tight_layout()
```

### Customization

#### Colors and Styles
```python
# Named colors
plt.plot(x, y, color='red')
plt.plot(x, y, color='#FF5733')  # Hex
plt.plot(x, y, color=(0.1, 0.2, 0.5))  # RGB

# Line styles
plt.plot(x, y, linestyle='-')   # Solid
plt.plot(x, y, linestyle='--')  # Dashed
plt.plot(x, y, linestyle=':')   # Dotted
plt.plot(x, y, linestyle='-.')  # Dash-dot
```

#### Markers
```python
plt.plot(x, y, marker='o')  # Circle
plt.plot(x, y, marker='s')  # Square
plt.plot(x, y, marker='^')  # Triangle
plt.plot(x, y, marker='*')  # Star
```

#### Figure Properties
```python
plt.figure(figsize=(12, 8), dpi=100)
plt.title('Title', fontsize=16, fontweight='bold')
plt.xlabel('X Label', fontsize=12)
plt.ylabel('Y Label', fontsize=12)
plt.grid(True, alpha=0.3)
plt.legend(loc='upper right')
```

### Advanced Features

#### Twin Axes
```python
fig, ax1 = plt.subplots()

ax1.plot(x, y1, 'b-')
ax1.set_ylabel('Y1', color='b')

ax2 = ax1.twinx()
ax2.plot(x, y2, 'r-')
ax2.set_ylabel('Y2', color='r')
```

#### Annotations
```python
plt.annotate('Peak', xy=(2, 1), xytext=(3, 1.5),
             arrowprops=dict(facecolor='black', shrink=0.05))
```

#### Colormaps
```python
plt.scatter(x, y, c=values, cmap='viridis', s=100)
plt.colorbar(label='Value')
```

### Saving Figures

```python
# Save as PNG
plt.savefig('plot.png', dpi=300, bbox_inches='tight')

# Save as PDF
plt.savefig('plot.pdf', format='pdf')

# Save as SVG
plt.savefig('plot.svg', format='svg')
```

## Visualization Gallery

### Statistical Plots
- Box plots: Distribution quartiles
- Violin plots: Distribution shape
- Error bars: Uncertainty visualization

### Time Series
- Line plots with dates
- Area plots for cumulative data
- Multiple series comparisons

### Categorical Data
- Grouped bar charts
- Stacked bar charts
- Horizontal bar charts

### Distribution
- Histograms
- KDE plots
- 2D histograms

## Learning Path

| Week | Topic | Materials |
|------|-------|-----------|
| 1 | Basics, line plots | Matplotlib.ipynb, Note 1 |
| 2 | Bar and histogram | Notes 2, 3 |
| 3 | Scatter and pie | Notes 4, 5 |
| 4 | Subplots and saving | Notes 6, 7 |
| 5 | Advanced styling | Advanced Matplotlib.ipynb |
| 6 | Practice | Practice notebook |

## Style Sheets

```python
# Use predefined styles
plt.style.use('seaborn')
plt.style.use('ggplot')
plt.style.use('dark_background')

# List available styles
print(plt.style.available)
```

## Integration with Seaborn

Reference materials include `Matplotlib , seaborn .docx.pdf` covering:
- Statistical visualizations
- Built-in themes
- Higher-level API
- Complex statistical plots

## Best Practices

1. **Choose appropriate plot types** for your data
2. **Use consistent color schemes** across related plots
3. **Label axes clearly** with units
4. **Add legends** when multiple series present
5. **Avoid chart junk** - keep it clean
6. **Consider colorblind-friendly palettes**
7. **Set appropriate figure size** for medium

## Quick Reference Cheat Sheet

The `Cheat Sheet.png` provides quick reference for:
- Plot types and syntax
- Common customization options
- Color and style codes
- Subplot arrangements

## Installation

```bash
git clone https://github.com/krish2248/Matplotlib.git
cd Matplotlib

# Install dependencies
pip install matplotlib numpy pandas jupyter

# Launch notebooks
jupyter notebook
```

## Requirements

- Python 3.8+
- Matplotlib 3.4+
- NumPy (for data generation)
- Pandas (for data handling)
- Jupyter Notebook

## Resources

- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
- [Matplotlib Gallery](https://matplotlib.org/stable/gallery/index.html)
- [Matplotlib Cheatsheets](https://matplotlib.org/cheatsheets/)

## Contributing

Contributions welcome:
- Additional plot examples
- Custom styling guides
- Practice exercises

## License

MIT License
