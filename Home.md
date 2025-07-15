```
 ██████╗ ███████╗███╗   ██╗ ██████╗ ██╗   ██╗██╗███████╗
██╔════╝ ██╔════╝████╗  ██║██╔═══██╗██║   ██║██║██╔════╝
██║  ███╗█████╗  ██╔██╗ ██║██║   ██║██║   ██║██║███████╗
██║   ██║██╔══╝  ██║╚██╗██║██║   ██║╚██╗ ██╔╝██║╚════██║
╚██████╔╝███████╗██║ ╚████║╚██████╔╝ ╚████╔╝ ██║███████║
╚═════╝ ╚══════╝╚═╝  ╚═══╝ ╚═════╝   ╚═══╝  ╚═╝╚══════╝
```
# GENOVIS: Genomics Visualization Toolkit

**Version 1.0**  
**Developers:** S. Salek Ardestani, E. Mohandesan  
**Contact:** siasia6650@gmail.com

---

## Overview

GENOVIS is a command-line suite for high-quality genomic data visualizations, including:
- Manhattan plots
- 3D PCA plots
- SNP density heatmaps
- Relationship matrices
- Admixture plots
- ROH (Runs of Homozygosity) visualization

---

## Table of Contents

- [Installation & Requirements](#installation--requirements)
- [General Usage](#general-usage)
- [Available Modules](#available-modules)
  - [manplot](#manplot)
  - [3dpca](#3dpca)
  - [mapden](#mapden)
- [Examples](#examples)
- [FAQ / Troubleshooting](#faq--troubleshooting)
- [Contact](#contact)

---

## Installation & Requirements

1. **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/genovis.git
    cd genovis
    ```

2. **Install dependencies:**
    ```bash
    pip install numpy pandas matplotlib seaborn
    ```

---

## General Usage

Use the main wrapper to access all modules:

python GENOVIS.py <command> [options]

Available commands:

3dpca

manplot

mapden

relmap

admix

rohpainter

## Available Modules

### manplot

Draws a Manhattan plot for genome-wide association/Selection signatures results.

Input:
Tab-delimited file with columns: Chromosome, Position, Value (Without headers).

Example usage:

```bash
python GENOVIS.py manplot --d Fst_results.txt --out plot --ft png
```

Main options:

--d Input file (chr, pos, value) (required)

--c Colormap (default: plasma)

--nc Number of colors (default: 10)

--x Figure width (default: 8.4)

--y Figure height (default: 4)

--f Font family (default: Calibri)

--fs Font size (default: 14)

--o Output file prefix (default: manplot_out)

--ft Output format (pdf, png, svg, etc.) (default: png)

### 3dpca

Plot a 3D-PCA plot,

Input:

--evec Eigenvector file

--eval Eigenvalue file

Example usage:
```bash
python GENOVIS.py 3dpca --evec eigenvec.txt --eval eigenval.txt --mode solid --ft pdf
```
