# Setup Guide

This document provides step-by-step instructions for setting up the iGEM RNA-seq analysis repository.

## Initial Git Setup

The repository has been initialized with the following structure:

```
iGEM_rnaseq_analysis/
├── .git/                    # Git repository (hidden)
├── .gitignore              # Files to exclude from version control
├── .gitattributes          # Git file handling rules
├── README.md               # Project overview and documentation
├── SETUP.md                # This file
├── environment.yml.template # Conda environment template
├── data/                   # Input data files (RNA-seq counts, metadata)
├── notebooks/              # Jupyter notebooks for analysis
├── scripts/                 # Python scripts for data processing
├── results/                 # Analysis outputs and figures
└── docs/                   # Additional documentation
```

## Next Steps

### 1. Configure Git (if not already done)

```bash
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### 2. Create Initial Commit

```bash
git add .
git commit -m "Initial commit: Repository framework setup"
```

### 3. Set Up Conda Environment

1. Copy the environment template:
```bash
cp environment.yml.template environment.yml
```

2. Customize `environment.yml` if needed (add/remove packages)

3. Create the environment:
```bash
conda env create -f environment.yml
conda activate iGEM_rnaseq
```

### 4. Add Remote Repository (when ready)

```bash
git remote add origin <your-repository-url>
git branch -M main  # If using 'main' instead of 'master'
git push -u origin main
```

## Data Organization

- **data/**: Place your input RNA-seq data files here
  - Expression matrices (e.g., `log_tpm.csv`)
  - Metadata files (e.g., `metadata.csv`)
  - Reference data from PRECISE-1K (if using)

- **notebooks/**: Jupyter notebooks for exploratory analysis and workflows

- **scripts/**: Reusable Python scripts for data processing pipelines

- **results/**: Output files from analyses (consider adding `results/.gitignore` if files are large)

- **docs/**: Additional documentation, protocols, or references

## Important Notes

- The `.gitignore` file is configured to exclude common Python artifacts, IDE files, and temporary files
- Large data files are commented out in `.gitignore` - uncomment relevant lines if you don't want to track them
- The `scikit-learn` version is pinned to 0.20.3 in the environment template due to ICA compatibility issues with newer versions

