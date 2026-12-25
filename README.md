# Pandas Notes

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Pandas-data%20analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Format-Jupyter%20Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
</p>

Practical, beginner-friendly notes for learning **Pandas** through small, runnable examples. The main notebook follows the workflow you use in real data analysis: load data, inspect it, select rows and columns, clean missing values, create features, and export results.

## What you will learn

- Series and DataFrames
- Reading and exporting CSV files
- Describing and inspecting datasets
- Selecting data with `loc`, `iloc`, masks, and slices
- Grouping, cross-tabulation, and basic plots
- Cleaning text and numeric columns
- Handling missing data
- Creating new columns and derived features
- Sampling and shuffling data

## Quick start

```bash
git clone https://github.com/Oblivion4004/Pandas.git
cd Pandas

python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

python -m pip install -r requirements.txt
jupyter notebook intro_pandas.ipynb
```

Run the notebook from the repository root so the relative path `data/car-sales.csv` resolves correctly.

## Repository layout

```text
.
├── data/
│   ├── car-sales.csv
│   ├── car-sales-missing-dropped.csv
│   └── exported-car-sales.csv
├── intro_pandas.ipynb     # guided notes and executable examples
├── requirements.txt
└── .gitignore
```

## Suggested study path

1. Read a section’s short explanation.
2. Run each cell and inspect the output.
3. Change one value or method and predict the result first.
4. Add a small question of your own to the end of the notebook.

## Data

The included car-sales CSV is intentionally small, so every transformation is easy to inspect. The notebook also demonstrates working with a public heart-disease dataset and a missing-data example.

## License

This repository is shared for educational use.
