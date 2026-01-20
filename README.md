# Cultural Investment as an Intangible Asset

This repository contains the data, code, and manuscript for a study examining how cultural and wellness-oriented investments relate to financial performance in REITs (2021-2024) and NYC fiscal data (1980-2023).

## Abstract
This study examines how cultural and wellness-oriented capital investments ('soft capital' or 'soft cultural investment') relate to financial performance at both organizational and urban scales. Using regression analysis, it analyzes the 10K disclosures of five REITs (2021-2024) and New York City's fiscal data (1980-2023) to evaluate empirical correlations between cultural investments and financial returns. Results show a positive and statistically significant association between experience-oriented spending (EOI) and revenue growth at the firm level with a 10-basis point improvement in EOI associated with a 1.36 percentage point increase in revenue growth, supporting the hypothesis that soft capital investments enhance financial outcomes. At the urban scale, the relationship remains positive while it unfolds over longer timeframes with a 1-point increase in soft cultural spending ratio corresponding to 64 basis point increase in revenue growth with a 5-year lag, reflecting the slower, structural nature of public investments. Together, the findings outline a framework for integrating soft cultural spending into financial analysis, which lays the groundwork to formalize a theoretical model for cultural investment behaviors.

Keywords: Soft Capital, Cultural Investment, Wellness Spending, Intangible Infrastructure, REITs, Strategic Value Creation

JEL Classification: M21, L25

## Repository Structure
- `manuscript/`: PDF version of the paper.
- `data/`: Processed datasets (`REITdata.csv`, NYC: `NYCdata.csv` `ny_gdp.csv` `ny_gdpCE.csv`).
- `code/`: Analysis scripts (`REITanalysis.ipynb`, `NYCanalysis.ipynb`).
- `figures/`: Visualizations (`REITchart.png`, `figure1_1.png`). ## Notes: converted from analysis & matplot results for better visualizations.
- `results/`: Analysis results (`AnalysisResultREIT.rtf`, `AnalysisResultNYC5yr.rtf`,`AnalysisResultNYC.rtf`).


## Requirements
To reproduce the analysis:
- Python 3.9+ (tested on 3.10–3.12)
- Jupyter Notebook or JupyterLab
- Packages: `panda`, `statsmodels`, `numpy`, `matplotlib`
- See `code/requirements.txt` for details.

Install dependencies:
pip install -r requirements.txt

## License
Creative Commons CC BY 4.0

The Python code and Jupyter notebooks are licensed under the **MIT License** (see `LICENSE_CODE`).

## Citation
Peng, Y., Cultural Investment as an Intangible Asset (November 16, 2025). Available at SSRN: https://ssrn.com/abstract=5957174