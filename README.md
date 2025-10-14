# CRISPRscreen_Bcell_RARA-VDR

This repository contains a single-cell RNA-seq analysis notebook (`scanpy_exp130_ravd.ipynb`) associated with the CRISPR screening study:

**_Unlocking Primary Human B Cell Biology with Functional Genomic Screens_**

The work establishes a functional genomics framework in primary human B cells and identifies the RARA/RXRB nuclear receptor complex as a key regulator of plasma cell differentiation. This dataset and notebook focus on the follow-up ligand validation studies using ATRA and Vitamin D.

---


## 🧬 CRISPR Screening Strategy

![Epigenetic CRISPR screen schematic](figures/epigenescreeningl.png)

This schematic illustrates the design of the epigenetic-focused CRISPR screen in primary human B cells, including guide selection, library construction, differentiation workflow, and FACS-based sorting.

---

## 🔸 Nuclear Receptor Ligand Validation

![NR ligand screening schematic](figures/NRligand.png)

Following the identification of RARA/RXRB as a repressive complex, nuclear receptor agonists (e.g., ATRA, Vitamin D) were tested to assess their effects on plasma cell differentiation and gene expression.

---


## Notebook

- **scanpy_exp130_ravd.ipynb**  
  Jupyter notebook for preprocessing, clustering, visualization, differential expression analysis and enrichment analysis using Scanpy and gseapy.


## Data

The notebook assumes Cell Ranger–processed outputs (GRCh38 reference) in standard 10x h5 format. Raw data are not included in the repository.

## Summary

The notebook compares control, RARA knockout, ATRA-treated, and Vitamin D–treated B cell populations. Analyses include quality control, clustering, marker-based annotation, differential expression, and pathway enrichment. The results highlight how retinoid and vitamin D signaling converge on ribosomal biogenesis and unfolded protein response pathways while differentially modulating plasma cell surface markers such as CD38, CD138, CCR10, and BCMA.

This analysis supports the broader conclusion that nuclear receptor pathways—including RARA/RXRB and VDR—are tunable regulators of plasma cell differentiation in primary human B cells.
