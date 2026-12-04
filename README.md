# RNA Toolbox

The RNA Toolbox is a comprehensive collection of bioinformatics tools for RNA functional genomics. The toolbox offers a wide range of resources for researchers to analyze, predict, and understand various aspects of RNA biology.

This repository is an overview: the tools themselves live in their own repositories, linked below. It is part of the [de.NBI](https://www.denbi.de/) service catalogue and replaces the former [RNA toolbox web page](https://bioinformatics.mdc-berlin.de/rna.html).

## Key benefits

- **Versatile analysis of ribosome profiling data:** including library quality control and pre-processing, identification of de novo translation events (including candidate neoantigens and microproteins) and quantification of (isoform-specific) translation rates.
- **Accurate mapping of protein-RNA interactions:** identify putative target sites of RNA-binding proteins, from cross-linking experimental data or deep neural network-based predictions.
- **Reproducible end-to-end pipelines:** from raw reads to HTML reports for RNA-seq and single-cell RNA-seq data.

## Tools

### Ribosome profiling (Ribo-seq)

- **[RiboseQC](https://github.com/ohlerlab/RiboseQC):** A comprehensive tool to quantify various aspects of ribosome profiling libraries and Ribo-seq preprocessing.
- **[RiboTaper](https://github.com/ohlerlab/RiboTaper):** A principled statistical approach to identify translated regions de novo, based on Fourier analysis and the multitaper test.
- **[ORFquant](https://github.com/ohlerlab/ORFquant):** The evolution of RiboTaper to quantify translation across multiple isoforms.

### RNA-binding protein (CLIP) tools

- **[clip_pipeline](https://github.com/ohlerlab/clip_pipeline):** A Snakemake pipeline that maps CLIP-seq reads (adapter trimming, deduplication, alignment) and calls peaks with PARalyzer or omniCLIP. It is designed for readthrough CLIP libraries such as PAR-CLIP and HITS-CLIP.
- **[PARalyzer](https://github.com/ohlerlab/PARalyzer):** A peak finder for protein-RNA interaction sites in PAR-CLIP data, helping to identify specific binding regions between proteins and RNAs.
- **[omniCLIP](https://github.com/ohlerlab/omniCLIP):** A Bayesian peak finder for protein-RNA interaction sites from various CLIP protocols, allowing for the detection or specification of protocol-specific diagnostic events to delineate binding sites.
- **[DeepRiPe](https://github.com/ohlerlab/DeepRiPe):** A deep neural network to predict RNA-binding protein targets, to identify their sequence specificity via network interpretation, and to quantify the effect of sequence variants.

### Analysis pipelines

- **[PiGx](https://github.com/BIMSBbioinfo/pigx):** A collection of reproducible genomics analysis pipelines, including RNA-seq and single-cell RNA-seq (Drop-seq). It also contains ChIP-seq and bisulfite-seq pipelines. Each pipeline is configured with a sample sheet and a settings file and produces HTML reports.

## Which tool for which question

| I want to... | My data | Tool |
|---|---|---|
| Check the quality of my Ribo-seq libraries and prepare them for analysis | Ribo-seq | [RiboseQC](https://github.com/ohlerlab/RiboseQC) |
| Find translated regions de novo | Ribo-seq | [RiboTaper](https://github.com/ohlerlab/RiboTaper) |
| Quantify translation across isoforms | Ribo-seq | [ORFquant](https://github.com/ohlerlab/ORFquant) |
| Go from raw CLIP reads to binding sites in one workflow | Readthrough CLIP-seq reads (e.g. PAR-CLIP, HITS-CLIP) | [clip_pipeline](https://github.com/ohlerlab/clip_pipeline) |
| Define protein-RNA binding sites | PAR-CLIP | [PARalyzer](https://github.com/ohlerlab/PARalyzer) |
| Define protein-RNA binding sites | CLIP data from various protocols | [omniCLIP](https://github.com/ohlerlab/omniCLIP) |
| Predict RNA-binding protein targets, learn their sequence specificity and score the effect of sequence variants | RNA sequence | [DeepRiPe](https://github.com/ohlerlab/DeepRiPe) |
| Run a complete, reproducible analysis from raw reads to a report | RNA-seq or single-cell RNA-seq (Drop-seq) | [PiGx](https://github.com/BIMSBbioinfo/pigx) |

## Typical workflows

- **Translation from Ribo-seq data:** use RiboseQC for quality control and preprocessing, then RiboTaper to identify translated regions, or ORFquant, its successor, to quantify translation per isoform.
- **Protein-RNA interactions:** run clip_pipeline to map CLIP-seq reads and call binding sites with PARalyzer (PAR-CLIP) or omniCLIP, or run the peak callers directly on your own alignments, and use DeepRiPe to predict targets and variant effects from sequence.
- **Routine RNA-seq or single-cell RNA-seq analysis:** run the PiGx RNAseq or scRNAseq pipeline from a sample sheet and a settings file to obtain HTML reports.

## Getting started

| Tool | Installation | Documentation |
|---|---|---|
| RiboseQC | `conda install -c conda-forge -c bioconda riboseqc` | [Repository](https://github.com/ohlerlab/RiboseQC) |
| RiboTaper | `conda install -c conda-forge -c bioconda ribotaper` (Linux 64-bit) | [Repository](https://github.com/ohlerlab/RiboTaper) |
| ORFquant | See the repository | [Repository](https://github.com/ohlerlab/ORFquant) |
| clip_pipeline | `git clone https://github.com/ohlerlab/clip_pipeline` (requires Snakemake and Singularity) | [Repository](https://github.com/ohlerlab/clip_pipeline) |
| PARalyzer | See the repository | [Repository](https://github.com/ohlerlab/PARalyzer) |
| omniCLIP | See the repository | [Repository](https://github.com/ohlerlab/omniCLIP) |
| DeepRiPe | See the repository | [Repository](https://github.com/ohlerlab/DeepRiPe) |
| PiGx | `guix install pigx` | [Repository](https://github.com/BIMSBbioinfo/pigx) |

## Publications

| Tool | Reference |
|---|---|
| PARalyzer | Corcoran et al., Genome Biology 2011. [10.1186/gb-2011-12-8-r79](https://doi.org/10.1186/gb-2011-12-8-r79) |
| omniCLIP | Drewe-Boss, Wessels & Ohler, Genome Biology 2018. [10.1186/s13059-018-1521-2](https://doi.org/10.1186/s13059-018-1521-2) |
| DeepRiPe | Ghanbari & Ohler, Genome Research 2020. [10.1101/gr.247494.118](https://doi.org/10.1101/gr.247494.118) |
| RiboTaper | Calviello et al., Nature Methods 2016. [10.1038/nmeth.3688](https://doi.org/10.1038/nmeth.3688) |
| ORFquant | Calviello, Hirsekorn & Ohler, Nature Structural & Molecular Biology 2020. [10.1038/s41594-020-0450-4](https://doi.org/10.1038/s41594-020-0450-4) |
| RiboseQC | Calviello, Sydow, Harnett & Ohler, bioRxiv 2019 (preprint). [10.1101/601468](https://doi.org/10.1101/601468) |
| PiGx | Wurmus et al., GigaScience 2018. [10.1093/gigascience/giy123](https://doi.org/10.1093/gigascience/giy123) |

Please cite the publication of each tool you use.

## Terms of use and licenses

This repository is an overview page: it contains descriptions and links only. Each tool is developed in its own repository and is released under its own license, so please check the `LICENSE` file of each tool repository before reusing the code.

| Tool | License |
|---|---|
| [RiboseQC](https://github.com/ohlerlab/RiboseQC) | See the repository |
| [RiboTaper](https://github.com/ohlerlab/RiboTaper) | See the repository |
| [ORFquant](https://github.com/ohlerlab/ORFquant) | GPL-3.0 |
| [clip_pipeline](https://github.com/ohlerlab/clip_pipeline) | See the repository |
| [PARalyzer](https://github.com/ohlerlab/PARalyzer) | See the repository |
| [omniCLIP](https://github.com/ohlerlab/omniCLIP) | GPL-3.0 |
| [DeepRiPe](https://github.com/ohlerlab/DeepRiPe) | GPL-3.0 |
| [PiGx](https://github.com/BIMSBbioinfo/pigx) | GPL-3.0 or later |

Please cite the publications listed above when you use a tool.

## Target audience

The RNA Toolbox is designed for researchers in the fields of molecular biology, bioinformatics, and computational biology. Currently maintained tools are particularly useful for scientists interested in understanding translation (via ribosome profiling, Ribo-seq) and other aspects of RNA metabolism, and their regulation via protein-RNA interactions.

## de.NBI service

<a href="https://www.denbi.de/"><img src="img/denbi-logo-color.svg" alt="de.NBI logo" width="220"></a>

The RNA Toolbox is a de.NBI service. Please help us improve by taking our short [user survey](https://www.surveymonkey.de/r/denbi-service?sc=rbc&tool=rna-toolbox).

## Maintainers and contact

Maintained at the Berlin Institute for Medical Systems Biology (BIMSB), Max Delbrück Center for Molecular Medicine in the Helmholtz Association:

- **Ohler lab** (RiboseQC, RiboTaper, ORFquant, clip_pipeline, PARalyzer, omniCLIP, DeepRiPe): <https://ohlerlab.mdc-berlin.de>
- **Akalin lab**, Bioinformatics and Omics Data Science Platform (PiGx): <https://bioinformatics.mdc-berlin.de>

To suggest a tool, or to report a broken link or a wrong description, please [open an issue](https://github.com/deNBI-MDC/RNA-toolbox/issues) in this repository. For questions about a specific tool, please use the issue tracker of that tool's repository.
