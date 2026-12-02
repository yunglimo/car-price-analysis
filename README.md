# car-price-analysis

CMP6202 - AI & ML Coursework

## Used-Car Price Prediction

This project compares regression models for predicting UK used-car listing prices in GBP. The model uses a vehicle-age proxy calculated as 2020 minus the vehicle year, along with mileage, tax, MPG, engine size, make, model, transmission, and fuel type. The year 2020 is the highest valid vehicle year in the combined dataset; it does not confirm when the listings were collected. The proxy may not represent each vehicle’s actual age when listed.

## Repository contents

- `notebooks/car_price_analysis.ipynb` — data loading, cleaning, exploratory analysis, feature engineering, model comparison, cross-validation, Random Forest tuning, and evaluation.
- `Datasets/` — the nine CSV files used in the analysis.

## Dataset

The dataset is the [100,000 UK Used Car Data set on Kaggle](https://www.kaggle.com/datasets/adityadesai13/used-car-dataset-ford-and-mercedes). Kaggle lists it as **CC0: Public Domain**. This license applies to the dataset only.

## How to run

1. Open `notebooks/car_price_analysis.ipynb` in Google Colab.
2. Select **Runtime → Run all**.
3. The notebook reads the CSV files from this public repository using the GitHub raw-data URL in its first code cell. An internet connection is required.

The notebook uses pandas, Matplotlib, Seaborn, and scikit-learn.
