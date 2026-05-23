# MacroFactor Personal Data Analysis

A data science portfolio project exploring personal nutrition and body composition data exported from [MacroFactor](https://macrofactorapp.com/).

## Goals

- Exploratory data analysis (EDA) of nutrition intake, body weight, and energy expenditure
- Identify patterns and trends over time
- Potential downstream analyses: habit clustering, adherence patterns, predictive modeling

## Project Structure

```
├── data/
│   ├── raw/          # Original MacroFactor CSV exports (gitignored)
│   └── processed/    # Cleaned/transformed data (gitignored)
├── notebooks/        # Jupyter notebooks
│   └── 01_eda.ipynb  # Exploratory data analysis
├── src/              # Reusable helper functions
└── requirements.txt
```

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

## Data

Data exported from MacroFactor (Settings → Export Data). Raw files are kept out of version control for privacy.
