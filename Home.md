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
- [Available Commands](#Available-Commands)
  - [mapden](#mapden)
  - [relmap](#relmap)
  - [3dpca](#3dpca)
  - [admix](#admix)
  - [rohpainter](#rohpainter)
  - [manplot](#manplot)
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

python GENOVIS.py <command[mapden, relmap, 3dpca, admix, rohpainter, manplot]> [options]

---

## Available Commands 
#### <i>mapden</i>

Required option:
##### <i>--m:</i> PLINK Genome map file (1th column: Chromosome, 2nd column: SNPID, 3rd column: Genetic distance (morgans), 4th column: Base-pair position, string)

##### <i>--i:</i> Genome index file (1st column:chromosome, 2nd column: size, string)

Optional options:

##### <i>--c:</i> Colormap user want to use (please see https://matplotlib.org/stable/users/explain/colors/colormaps.html, default: plasma, string)

##### <i>--Chr:</i> Chromosomal prefix(chr,chromosome, contig or ..., default=Chr, string)

##### <i>--x:</i> Figure width (default: 8, float)

##### <i>--y:</i> Figure height (default: 5, float)

##### <i>--b:</i> Bin size (Mbp, default=1, integer)

##### <i>--pad:</i> Distance between legend and main figure (default=0.05)

##### <i>--f:</i> Font family (default: Calibri, string)

##### <i>--fs:</i> Font size (default: 14, float)

##### <i>--dpi:</i> Pixel density (default: 300, integer)

##### <i>--ft:</i> Output format (formats: pdf, tif, tiff, jpg, jpeg, eps, pgf, png, ps, raw, rgba, svgz, svg or webp, default: png, string)

##### <i>--o:</i> Output file prefix (default: mapden, string)

Example usage:

```bash
python GENOVIS.py mapden --m sheep_maf_0.01_geno0.1_hwe_min0.1.map --fs 12 --f "Times New Roman" --o mapden --ft jpg --Chr "OA" --i sheep_genome_index.txt --c OrRd
```
![mapden](https://github.com/user-attachments/assets/6a64dbb6-c83c-4fcb-9c36-6029b5548640)

---

#### <i>relmap</i>
Draws a heatmap plot for relationship matrices.

Input:

There are two options: 

1. A columnar dataframe (1st column: population label 1, 2nd column: individual ID 1, 3rd column:  population label 2, 4th column: individual ID 2, 5th column: relationship value)

2. A square matrix

Required option:
##### <i>--rf:</i> Format of relationship matrix ("col" or "mat", string)
##### <i>--relfile:</i> Relationship file (matrix or table, string)
##### <i>--matindex:</i> Index of relationship matrix (it is required if you are using --rf mat, matindex: A dataframe including two columns: Population labels and individual IDs, string)

Optional options:

##### <i>--mask:</i> Mask diagonal elements ("true" or "false", string)
##### <i>--f:</i> Font family (string) of figure (default: Calibri, string)
##### <i>--a:</i> Annotation of heatmap plot ("true" or "false", default: false, string)
##### <i>--av:</i> Output for averages of relationships among populations ("true" or "false", default: false, string)
##### <i>--afs:</i> Font size of annotations (default: 6, float)
##### <i>--x:</i> Width size (float) of figure (default: 14, float)
##### <i>--y:</i> Height size (float) of figure (default: 10, float)
##### <i>--sl:</i> Show individual labels ("true" or "false", default: false, string)
##### <i>--xyfs:</i> Font size of individual labels (default=1, float)
##### <i>--lw:</i> Size of separator lines (default=0.45, float)
##### <i>--c:</i> Colormap (string) user wants to use (please see https://matplotlib.org/stable/users/explain/colors/colormaps.html, default: YlOrRd)
##### <i>--lc:</i> Color of separator lines (default: black, string)
##### <i>--t:</i> Title of legend (default: Relationship, string)
##### <i>--pfs:</i> Fontsize of population lables (default=12, float)
##### <i>--o:</i> Output file prefix (default: Relmap, string)
##### <i>--dpi:</i> Pixel density (integer) of figure (default: 300)
##### <i>--ft:</i> Output format (formats: pdf, tif, tiff, jpg, jpeg, eps, pgf, png, ps, raw, rgba, svgz, svg or webp, default: png, string)

Example usage:

```bash
python GENOVIS.py relmap --rf mat --relfile GRM.rel --matindex GRM.rel.id --t “Relationship" --c viridis --sl false --x 6 --y 3 --xyf 10 --pfs 6 --f "Times New Roman" --av true --o main_relmap --ft jpg --dpi 2000
```

![main_relmap](https://github.com/user-attachments/assets/f749e1d7-d86a-4238-bf89-289cd09644c5)

```bash
python GENOVIS.py relmap --rf col --relfile Relmap_pop_avg.col --t “Relationship" --c viridis --sl false --x 6 --y 3 --xyf 10 --pfs 6 --f "Times New Roman" --ft svg --av false --a true
```

![Relmap](https://github.com/user-attachments/assets/7c0f187b-995e-4a2d-b65a-a856f3953f37)


---
#### <i>3dpca</i>
Visualizes PCA results in three dimensions

Input:




---
#### <i>admix</i>
Draws admixture proportions across individuals

Input:

Tab-delimited file with columns: 1st column: population label, 2nd column: Individual IDs, 3rd column: K1 to Kn (Without headers)

Required option:

##### <i>--d:</i> Input dataframe (1st column: population label, 2nd column: Individual IDs, 3rd column: K1 to Kn)

Optional options:

##### <i>--c:</i> Colormap (string) user wants to use (please see https://matplotlib.org/stable/users/explain/colors/colormaps.html, default: plasma)
##### <i>--sl:</i> Show individual labels ("true" or "false", default: false, string)
##### <i>--x:</i> Width size (float) of figure (default: 8.4, float)
##### <i>--y:</i> Height size (float) of figure (default: 4, float)
##### <i>--f:</i> Font family (string) of figure (default: Calibri, string)
##### <i>--fs:</i> Font size (default: 14, float)
##### <i>--o:</i> Output file prefix (default: admix_plot, string)
##### <i>--dpi:</i> Pixel density (integer) of figure (default: 300)
##### <i>--ft:</i> Output format (formats: pdf, tif, tiff, jpg, jpeg, eps, pgf, png, ps, raw, rgba, svgz, svg or webp, default: png, string)

Example usage:

```bash
python GENOVIS.py admix --d K11.txt --f "Times New Roman" --o K11 --x 12 --y 3 --fs 12 --ft jpg --dpi 3000 --c gnuplot
```

![K11](https://github.com/user-attachments/assets/77e97caf-6493-46f8-b941-b88252d06f6c)

---

#### <i>manplot</i>
Draws a Manhattan plot for genome-wide association/Selection signatures results.

Input:

Tab-delimited file with columns: Chromosome, Position, Value (Without headers).

Required option:

##### <i>--d:</i> Input dataframe (1th column:chromosome, 2th column:position, 3th column:value, string)

Optional options:

##### <i>--c:</i> Colormap (string) user wants to use (please see https://matplotlib.org/stable/users/explain/colors/colormaps.html, default: plasma)
##### <i>--nc:</i> Number of colors (integer) to choose from colormap (default: 10)
##### <i>--a:</i> The alpha blending value (float), between 0 (transparent) and 1 (opaque)
##### <i>--sug1:</i> Suggestive line 1 (float) to highlight significant SNPs (default: None)
##### <i>--sug1c:</i> Color (string) of suggestive line 1 (default: None)
##### <i>--sug2:</i> Suggestive line 2 (float) to highlight significant SNPs (default: None)
##### <i>--sug2c:</i> Color (string) of suggestive line 2 (default: None)
##### <i>--x:</i> Width size (float) of figure (default: 8.4)
##### <i>--xlab:</i> Label (string) of X axis (default: Chromosome)
##### <i>--xt:</i>  Font size (float) of xticks (default: 9)
##### <i>--y:</i>  Height (float) of figure (default: 4)
##### <i>--ylab:</i> Label (string) of Y axis (default: "Value")
##### <i>--yt:</i>  Font size (float) of yticks (default: 9)
##### <i>--f:</i> Font family (string) of figure (default: Calibri)
##### <i>--fs:</i> Font size (float) of X and Y lables(default: 14)
##### <i>--o:</i> Output file prefix (default: manplot_out, string)
##### <i>--dpi:</i> Pixel density (integer) of figure (default: 300)
##### <i>--ft:</i> Output format (formats: pdf, tif, tiff, jpg, jpeg, eps, pgf, png, ps, raw, rgba, svgz, svg or webp, default: png, string)


Example usage:

```bash
python GENOVIS.py manplot --d Pi.txt --c tab20 --nc 10 --ylab “π” --f "Times New Roman" --o manplot --ft jpg --dpi 4000 --sug1 0.0000158384 --sug2 0.000000236241 --s 1 --sug1c red --sug2c blue
```

![Pi](https://github.com/user-attachments/assets/07bbb9f2-0bbb-4892-84a9-d2506813b259)

---


