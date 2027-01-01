# ATG_Unemployment_Analysis

Task 2 submission for the **AI Tech Gen Technologies** Data Science Internship: cleaning, exploring, and visualizing unemployment-rate trends, COVID-19 impacts, and seasonality.

## Dataset
Place your unemployment CSV at `data/unemployment.csv` (for example, the India unemployment dataset from Kaggle/CMIE with `Region`, `Date`, and `Estimated Unemployment Rate (%)` columns). If no file is found, the script creates a small fallback CSV so the workflow can still be tested.

## Project Structure
- `unemployment_analysis.py` — Data cleaning, COVID-19 period comparison, seasonality analysis, peak detection, and chart generation.
- `requirements.txt` — Python dependencies.
- `data/unemployment.csv` — Input dataset.
- `outputs/` — Generated trend, COVID-19 comparison, and monthly seasonality charts.

## How to Run
```bash
pip install -r requirements.txt
python unemployment_analysis.py
