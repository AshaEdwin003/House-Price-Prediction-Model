# California Housing Price Prediction 🏡

This project employs advanced machine learning techniques, including feature engineering and hyperparameter tuning with XGBoost, to accurately predict median house values in California districts.

## Project Structure

* **`notebooks/`**: Contains the full analysis pipeline, from Exploratory Data Analysis (EDA) to model training.
* **`data/`**: Holds the primary `housing.csv` dataset.
* **`models/`**: Stores the final, trained `XGBoost` model and the `ColumnTransformer` preprocessor for deployment.

## Key Results

The final XGBoost model achieved an **R² score of 0.839** and an **RMSE of $45,917** on the test set, demonstrating robust performance on a complex, non-linear dataset.

## Setup and Installation

1.  Clone the repository: `git clone https://github.com/AshaEdwin003/House-Price-Prediction-Model`
2.  Install dependencies: `pip install -r requirements.txt`
3.  Run the notebooks in order: `01_EDA.ipynb` then `02_Feature_Engineering_and_Modeling.ipynb`.