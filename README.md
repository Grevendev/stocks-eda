# Stocks Daily Price - Exploratory Data Analysis (EDA)

This repository contains a Jupyter Notebook that performs a complete exploratory data analysis (EDA) on the **Stocks Daily Price** dataset.
The goal of the notebook is to explore large-scale historical stock price data, clean and validate it, compute derived metrics and visualize trends for the most actively traded symbols.

The analysis is designed to be **reproducible**, **transparent** and **easy to run locally**.

---

## Project Overview

The notebook walks through a structured EDA workflow:

1. **Data loading**
  - Downloads the dataset from Hugging Face (only once).
  - Saves it locally as a Parquet file for fast repeated loading.

2. **Data inspection**
  - Examines schema, data types, memory usage and basic statistics.

3. **Data cleaning**
  - Converts date columns
  - Sorts data by symbol and date
  - Detects and removes duplicates
  - Handles missing values
  - Ensures the dataset is consistent and analysis-ready

4. **Feature engineering**
  - Computes daily returns per symbol
  - Extracts the top traded tickers for focused analysis

5. **Visualization**
  - Plots long-term price trends
  - Highlights key events (e.g., highest closing price)
  - Prepares the foundation for further volatility and performance analysis

The notebook is intentionally written to be readable and educational, with clear explanantions for each step. 

---

## Repository Structure
```
── data/
│   └── stocks_daily_price.parquet   # Local binary dataset (ignored by Git)
├── notebooks/
│   └── stocks_eda.ipynb             # Main analysis notebook
├── README.md
└── .gitignore
```


The `data/` directory is intentionally empty in the repository.
The dataset is generated locally when you run the notebook.

---

## Requirements

To run the notebook, you need:

- Python 3.10+
- A virtual environment (recommended)
- The following Python packages:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - datasets (Hugging Face)
  - pyarrow

Install dependencies:

```bash
pip install -r requirements.txt 

```
## How to Run the Notebook

1. Clone the repository

git clone <your-repo-url>
cd <your-repo>

2. Create and activate a virtual environment

python -m venv .venv
source .venv/bin/activate   # macOS/Linux
.venv\Scripts\activate      # Windows

3. Install dependencies

pip install -r requirements.txt

4. Start Jupyter

jupyter notebook

5. Open the notebook
Navigate to:
notebooks/stocks_eda.ipynb

6. Run all cells
The first run will:

Download the dataset from Hugging Face

Convert it to a local Parquet file

Store it under data/stocks_daily_price.parquet

Subsequent runs will load the Parquet file directly, avoiding rate limits and improving performance.

## About the Data File (Parquet Format)

The dataset is stored locally as:
data/stocks_daily_price.parquet

## Why Parquet?
- It is binary, not text
- It is column-oriented
- It is highly compressed
- It loads much faster than CSV
- It supports efficient slicing (e.g., reading only columns)

Opening the file in a text editor will show unreadable bytes such as: 

PAR1 ...

This is normal.
It is not ecrypted - it is simply a binary analytical format. 

## Reproducing the Dataset
If you need to regenerate the dataset:
from datasets import load_dataset
import pandas as pd

ds = load_dataset("paperswithbacktest/Stocks-Daily-Price")
df = ds["train"].to_pandas()
df.to_parquet("data/stocks_daily_price.parquet")

## What the Notebook Demonstrates
- Handling large datasets (25M+ rows)
- Efficient data loading strategies
- Data cleaning best practices
- Working with time series data
- Identifying duplicates and missing values
- Feature engineering (daily returns)
- Visualizing long-term stock trends
- Building reproducible analytical workflows

## Notes for Contributors
- Do not commit Parquet files or raw datasets.
- Keep the notebook clean and well-documented.
- Use virtual environments to avoid dependency conflicts.
- Follow the existing structure for additional analyses. 

## License
This project is for educational and analytical purposes.
Refer to the dataset’s Hugging Face page for licensing details.


