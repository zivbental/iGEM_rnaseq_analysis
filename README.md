# iGEM RNA-seq Analysis

This repository contains RNA-seq analysis workflows and scripts for processing and analyzing RNA sequencing data, based on the PRECISE-1K framework.

## Overview

This project is inspired by the PRECISE-1K RNA-seq compendium for *Escherichia coli* developed by the Systems Biology Research Group (SBRG) at UC San Diego. PRECISE-1K provides a high-fidelity expression knowledgebase and iModulon analysis framework for *E. coli* RNA-seq data.

**Reference Papers:**
- [PRECISE-1K: A high-fidelity E. coli RNA-seq compendium](https://academic.oup.com/nar/article/51/19/10176/7275012)

**Reference Repositories:**
- [precise-db](https://github.com/SBRG/precise-db) - Main PRECISE dataset repository
- [precise1k](https://github.com/SBRG/precise1k) - PRECISE-1K repository
- [precise1k-analyze](https://github.com/SBRG/precise1k-analyze) - Analysis framework for new data

## Project Structure

```
iGEM_rnaseq_analysis/
├── data/              # Input data files (RNA-seq counts, metadata)
├── notebooks/         # Jupyter notebooks for analysis
├── scripts/           # Python scripts for data processing
├── results/           # Analysis outputs and figures
└── docs/              # Documentation
```

## Setup

### Prerequisites

- Python 3.6 or greater
- Jupyter Lab/Notebook
- Conda (recommended for environment management)

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd iGEM_rnaseq_analysis
```

2. Create and activate a conda environment (environment.yml to be added):
```bash
conda env create -f environment.yml
conda activate iGEM_rnaseq
```

3. Install required packages:
```bash
pip install pymodulon jupyterlab pandas numpy scipy scikit-learn matplotlib seaborn
```

**Note:** For iModulon analysis, `scikit-learn` version must be ≤ 0.20.3 (versions above this cause errors with ICA).

## Usage

This repository will contain workflows for:
- RNA-seq data preprocessing and normalization
- Integration with PRECISE-1K expression knowledgebase
- iModulon activity inference
- Differential expression analysis
- Visualization and interpretation

## Data Format

Input data should follow PRECISE-1K conventions:
- **Expression data**: Log-transformed TPM values (log_tpm.csv)
- **Metadata**: Experimental conditions and sample information (metadata.csv)

## License

[To be determined]

## Citation

If you use methods or data from PRECISE-1K in your analysis, please cite:

> PRECISE-1K: A high-fidelity E. coli RNA-seq compendium. [NAR 2023](https://academic.oup.com/nar/article/51/19/10176/7275012)

## Acknowledgments

This project builds upon the PRECISE-1K framework developed by the Systems Biology Research Group at UC San Diego.

