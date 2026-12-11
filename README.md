# Shark Attacks: Data Cleaning with Pandas

This repository contains a Jupyter notebook for cleaning and exploring shark attack records.

## Repository contents

- `shark_attacks_miniproject.ipynb` — data cleaning and analysis notebook.
- `Shark_atacks_file.xls` — source spreadsheet read by the notebook.

## Presentation

[View the project presentation](https://docs.google.com/presentation/d/1P4m9SCfGcHeAaIm8hV9XKYf8MvCOszfMvYOXrqKWldM/edit?usp=sharing)

## Requirements

Python 3, Jupyter Notebook, pandas, and `xlrd` to read the `.xls` file.

Install the required packages with:

```bash
python -m pip install pandas xlrd notebook
```

## Run the notebook

From the repository folder, open the notebook:

```bash
jupyter notebook shark_attacks_miniproject.ipynb
```

Run the cells in order. The notebook reads `Shark_atacks_file.xls` from the same folder; keep this filename exactly as written.

## Analysis overview

The notebook checks missing values, standardizes selected text fields, maps attack type and sex categories, and explores attack records by sex, location, and activity. Its comparisons report the proportion of classified attacks marked as provoked within each group. In the saved results, that proportion is 11.27% for men and 4.26% for women, and 10.31% for Florida men and 12.77% for men in the rest of the USA.

These are descriptive results from recorded incidents. They do not account for population size or time spent in the water and should not be read as individual risk estimates.
