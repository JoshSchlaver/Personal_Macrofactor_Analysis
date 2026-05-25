# MacroFactor Personal Data Analysis

A data science portfolio project exploring personal nutrition and body composition data exported from [MacroFactor](https://macrofactorapp.com/).

This project serves a dual purpose: it's a genuine analysis of my own health data, and an intentional experiment in using [Claude Code](https://claude.ai/code) as a collaborative tool throughout the data science workflow — from project scaffolding and EDA to feature engineering and insight documentation. I'm experienced with this kind of work independently; the goal here was to explore how AI assistance fits into the process and where it adds (or doesn't add) value.

## Goals

- Exploratory data analysis (EDA) of nutrition intake, body weight, and energy expenditure
- Identify patterns and trends over time
- Modeling: detrended calorie–weight correlation, consistency regression, week-type clustering

## Project Structure

```
├── data/
│   ├── raw/          # Original MacroFactor CSV exports (gitignored)
│   └── processed/    # Cleaned/transformed data (gitignored)
├── notebooks/        # Jupyter notebooks
│   ├── 01_eda.ipynb  # Exploratory data analysis
│   └── 02_modeling.ipynb  # Consistency & weight loss modeling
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
