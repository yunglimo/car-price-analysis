# car-price-analysis
CMP6202 - AI &amp; ML Coursework

# Used-Car Price Prediction

This project uses regression models to predict UK used-car listing prices in GBP. The model uses year, mileage, tax, MPG, engine size, make, model, transmission, and fuel type.

## Repository contents

- `notebooks/car_price_analysis.ipynb` — data inspection, cleaning, exploratory analysis, model comparison, tuning, and evaluation.
- `Datasets/` — the nine CSV files used in the analysis.

## Dataset

The dataset is the [100,000 UK Used Car Data set on Kaggle](https://www.kaggle.com/datasets/adityadesai13/used-car-dataset-ford-and-mercedes). The dataset is listed as **CC0: Public Domain**. This license applies to the dataset only.

## How to run

1. Open `notebooks/car_price_analysis.ipynb` in Google Colab.
2. Select **Runtime → Run all**.
3. The notebook reads the CSV files from this public repository using the GitHub raw data URL set in its first code cell. An internet connection is required.

The notebook uses pandas, NumPy, Matplotlib, and scikit-learn.
