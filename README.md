# Berlin RNA Toolbox

The Berlin RNA Toolbox is a comprehensive collection of bioinformatics tools for RNA functional genomics. The toolbox offers a wide range of resources for researchers to analyze, predict, and understand various aspects of RNA biology.

This repository is an overview: the tools themselves live in their own repositories, linked below. It is part of the [de.NBI](https://www.denbi.de/) service catalogue and replaces the former [Berlin RNA Toolbox web page](https://bioinformatics.mdc-berlin.de/rna.html).

## Key Benefits

- **Versatile analysis of ribosome profiling data:** including library quality control and pre-processing, identification of de novo translation events (including candidate neoantigens and microproteins) and quantification of (isoform-specific) translation rates.
- **Accurate mapping of protein-RNA interactions:** identify putative target sites of RNA-binding proteins, from cross-linking experimental data or deep neural network-based predictions.

## Tools

### Ribosome profiling (Ribo-seq)

- **[RiboTaper](https://github.com/ohlerlab/RiboTaper):** A principled statistical approach to identify translated regions de novo, based on Fourier analysis and the multitaper test.
- **[ORFquant](https://github.com/ohlerlab/ORFquant):** The evolution of RiboTaper to quantify translation across multiple isoforms.
- **[RiboseQC](https://github.com/ohlerlab/RiboseQC):** A comprehensive tool to quantify various aspects of ribosome profiling libraries and Ribo-seq preprocessing.

### RNA-binding protein (CLIP) tools

- **PARalyzer:** A peak finder for protein-RNA interaction sites in PAR-CLIP data, helping to identify specific binding regions between proteins and RNAs.
- **[omniCLIP](https://github.com/ohlerlab/omniCLIP):** A Bayesian peak finder for protein-RNA interaction sites from various CLIP protocols, allowing for the detection or specification of protocol-specific diagnostic events to delineate binding sites.
- **[DeepRiPe](https://github.com/ohlerlab/DeepRiPe):** A deep neural network to predict RNA-binding protein targets, to identify their sequence specificity via network interpretation, and to quantify the effect of sequence variants.
<!-- TODO: add the PARalyzer link once Isabell's new repository exists, e.g. [PARalyzer](https://github.com/ohlerlab/PARalyzer) -->
<!-- TODO: add clip_pipeline (https://github.com/ohlerlab/clip_pipeline) with a one-line description, if Uwe confirms it belongs here -->

## Publications

| Tool | Reference |
|---|---|
| PARalyzer | Corcoran et al., Genome Biology 2011. [10.1186/gb-2011-12-8-r79](https://doi.org/10.1186/gb-2011-12-8-r79) |
| omniCLIP | Drewe-Boss, Wessels & Ohler, Genome Biology 2018. [10.1186/s13059-018-1521-2](https://doi.org/10.1186/s13059-018-1521-2) |
| DeepRiPe | Ghanbari & Ohler, Genome Research 2020. [10.1101/gr.247494.118](https://doi.org/10.1101/gr.247494.118) |
| RiboTaper | Calviello et al., Nature Methods 2016. [10.1038/nmeth.3688](https://doi.org/10.1038/nmeth.3688) |
| ORFquant | Calviello, Hirsekorn & Ohler, Nature Structural & Molecular Biology 2020. [10.1038/s41594-020-0450-4](https://doi.org/10.1038/s41594-020-0450-4) |
| RiboseQC | Calviello, Sydow, Harnett & Ohler, bioRxiv 2019 (preprint). [10.1101/601468](https://doi.org/10.1101/601468) |

## Target Audience

The Berlin RNA Toolbox is designed for researchers in the fields of molecular biology, bioinformatics, and computational biology. Currently maintained tools are particularly useful for scientists interested in understanding translation (via ribosome profiling, Ribo-seq) and other aspects of RNA metabolism, and their regulation via protein-RNA interactions.

## Terms of use and licenses

This repository is an overview page: it contains descriptions and links only. Each tool is developed in its own repository and is released under its own license, so please check the `LICENSE` file of each tool repository before reusing the code. Please cite the publications listed above when you use a tool.

## Contact

Ohler lab, Berlin Institute for Medical Systems Biology (BIMSB), Max Delbrück Center for Molecular Medicine in the Helmholtz Association: <https://ohlerlab.mdc-berlin.de>
