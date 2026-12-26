Autophagy Pathway & Gene Expression Analysis in Python

A Python-based computational workflow for analyzing autophagy-related gene expression, pathway enrichment, and cellular markers across experimental conditions.

Overview

This repository contains scripts and pipelines developed to investigate autophagy mechanisms—such as autophagosome formation, lysosomal degradation, and regulatory signaling (e.g., mTOR, AMPK, ULK1, LC3/MAP1LC3B, SQSTM1/p62). It covers data preprocessing, differential expression analysis, statistical testing, and publication-ready visualizations.

Repository Structure

Show Code
Download diagram SVG

Key Features

• Data Ingestion & Preprocessing: Automated loading of count matrices and spreadsheets (.csv, .xlsx), missing-value handling, and expression normalization.
• Differential Expression & Statistics: Statistical comparison of autophagy gene sets across control and treatment/infection groups with multiple-testing correction.
• Pathway & Marker Profiling: Targeted evaluation of core autophagy genes and pathway activity scores.
• Publication-Ready Visualizations: Automated generation of clustered heatmaps, bar charts, forest plots, and UMAP/PCA embeddings.

Installation

1. Clone this repository:bash
git clone https://github.com/your-username/autophagy-python-analysis.git
cd autophagy-python-analysis
Use code with caution.
2. Create a virtual environment (recommended) and install dependencies:bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
Use code with caution.

Core Dependencies

• Data Manipulation & Math: pandas, numpy, scipy, statsmodels
• Visualization: matplotlib, seaborn
• Single-Cell / Bioinformatics (if applicable): scanpy, anndata, gseapy
• File I/O: openpyxl

Usage

1. Place your input expression matrix or metadata files inside the data/ directory.
2. Run the preprocessing and analysis scripts:bash
python scripts/preprocess.py --input data/expression_matrix.xlsx
python scripts/dge_analysis.py --input data/processed_data.csv --output results/
Use code with caution.
3. Generate figures:bash
python scripts/visualize.py --results results/dge_summary.csv
Use code with caution.

Results & Outputs

• Statistical Summaries: Tabulated log2 fold changes, p-values, and adjusted p-values saved in results/.
• Visualizations: High-resolution (300 DPI) heatmaps, comparative bar plots, and distribution charts exported as .png and .pdf.

Citation & Acknowledgments

If you use or adapt this code for your research, please cite this repository or the associated manuscript:
bibtex
@misc{autophagy_python_work,
  author = {K.Bharathi bai},
  title = {Autophagy Pathway & Gene Expression Analysis in Python},
  year = {2026},
  publisher = {GitHub},
  journal = {GitHub repository}
}
Use code with caution.

License

This project is licensed under the MIT License. See the LICENSE file for details.
