# Shark Attacks: Data Cleaning with Pandas

This repository contains a Jupyter notebook that cleans and explores shark attack records, plus the source spreadsheet and a presentation of the results.

## Files

- `shark_attacks_miniproject.ipynb` — data cleaning and analysis.
- `Shark_atacks_file.xls` — source dataset used by the notebook.
- `shark_attacks_presentation.pdf` — presentation of the analysis.

## Requirements

Python 3, Jupyter Notebook, pandas, and `xlrd` to read the `.xls` file.

Install the packages with:

```bash
python -m pip install pandas xlrd notebook
```

## Run

Open the notebook from the repository folder:

```bash
jupyter notebook shark_attacks_miniproject.ipynb
```

Run the cells in order. The notebook reads `Shark_atacks_file.xls` from the same folder; keep this filename exactly as written.

## Analysis

The notebook checks missing values, standardizes selected text fields, maps attack type and sex categories, and explores attack records by sex, location, and activity. Its comparisons report the proportion of classified attacks marked as provoked within each group. In the saved results, that proportion is 11.27% for men and 4.26% for women; for Florida men and men in the rest of the USA, it is 10.31% and 12.77%, respectively.

These are descriptive results from recorded incidents. They do not account for population size or time spent in the water, so they should not be interpreted as individual risk estimates.
