```
 ██████╗ ███████╗███╗   ██╗ ██████╗ ██╗   ██╗██╗███████╗
██╔════╝ ██╔════╝████╗  ██║██╔═══██╗██║   ██║██║██╔════╝
██║  ███╗█████╗  ██╔██╗ ██║██║   ██║██║   ██║██║███████╗
██║   ██║██╔══╝  ██║╚██╗██║██║   ██║╚██╗ ██╔╝██║╚════██║
╚██████╔╝███████╗██║ ╚████║╚██████╔╝ ╚████╔╝ ██║███████║
╚═════╝ ╚══════╝╚═╝  ╚═══╝ ╚═════╝   ╚═══╝  ╚═╝╚══════╝
```
# GENOVIS: Population Genomics Visualization Toolkit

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

#### <i>3dpca</i>

#### <i>manplot</i>
Draws a Manhattan plot for genome-wide association/Selection signatures results.

Input:
Tab-delimited file with columns: Chromosome, Position, Value (Without headers).

Example usage:

```bash
python GENOVIS.py manplot --d Pi.txt --c tab20 --nc 10 --ylab “π” --f "Times New Roman" --o Pi --ft jpg --dpi 4000 --sug1 0.0000158384 --sug2 0.000000236241 --s 1 --sug1c red --sug2c blue
```

Required option:

##### <i>--d:</i> input dataframe(1th column:chromosome, 2th column:position, 3th column:value)

Optional options:

##### <i>--c:</i> Colormap user want to use (please see https://matplotlib.org/stable/users/explain/colors/colormaps.html, default: plasma, string)

##### <i>--nc:</i> Number of colors to chose from colormap (default: 10, integer)

##### <i>--a:</i> The alpha blending value, between 0 (transparent) and 1 (opaque)

##### <i>--sug1:</i> Suggestive line 1 (default:None, float)

##### <i>--sug1c:</i> Color of suggestive line 1 (default:None, string)

##### <i>--sug2:</i> Suggestive line 2 (default:None, float)

##### <i>--sug2c:</i> Color of suggestive line 2 (default:None, string)

##### <i>--x:</i> Figure width (default: 8.4, float)

##### <i>--xlab:</i> X axis label (default:Chromosome, string)

##### <i>--xt:</i>  Font size of xticks default: 9, float)

##### <i>--y:</i> Figure height (default: 4, float)

##### <i>--ylab:</i> Y axis label (default:Value, string)

##### <i>--yt:</i>  Font size of yticks (default: 9, float)

##### <i>--f:</i> Font family (default: Calibri, string)

##### <i>--fs:</i> Font size (default: 14, float)

##### <i>--o:</i> Output file prefix (default: manplot_out, string)

##### <i>--dpi:</i> Pixel density (default: 300, integer)

##### <i>--ft:</i> Output format (pdf, tif, tiff, jpg, jpeg, eps, pgf, png, ps, raw, rgba, svgz, svg or webp) (default: png, string)

#### <i>mapden</i>

##### <i>--m:</i> PLINK Genome map file (1th column: Chromosome, 2nd column: SNPID, 3rd column: Genetic distance (morgans), 4th column: Base-pair position)

##### <i>--dpi:</i> Pixel density (default: 300, integer)

#### <i>relmap</i>

#### <i>admix</i>

#### <i>rohpainter</i>

## Available Modules

### <i>manplot</i>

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

### <i>3dpca</i>

Plot a 3D-PCA plot,

Input:

--evec Eigenvector file

--eval Eigenvalue file

Example usage:
```bash
python GENOVIS.py 3dpca --evec eigenvec.txt --eval eigenval.txt --mode solid --ft pdf
```
