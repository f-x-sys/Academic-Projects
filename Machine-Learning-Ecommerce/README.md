# Machine Learning — E-Commerce Delivery

Machine learning project analyzing e-commerce delivery and shipping data to explore operational patterns and develop predictive regression models.

## Project Overview

The project follows an end-to-end machine learning workflow:

1. Data setup and validation
2. Data exploration and feature discovery
3. Exploratory data analysis (EDA)
4. Data preprocessing and feature engineering
5. Model development
6. Model evaluation and comparison
7. Final evaluation and conclusions

## Models

The analysis evaluates several regression approaches, including:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- Random Forest hyperparameter tuning with GridSearchCV

Additional techniques include cross-validation, preprocessing pipelines, categorical encoding, feature scaling, imputation, and outlier detection.

## Repository Structure

    Machine-Learning-Ecommerce/
    ├── Data/
    │   └── README.md
    ├── Notebook/
    │   └── Machine-Learning-Ecommerce.ipynb
    ├── .gitignore
    ├── README.md
    └── requirements.txt

The dataset itself is not included in this repository. See `Data/README.md` for the original Kaggle source and setup instructions.

## Requirements

- Python 3.7+
- NumPy
- pandas
- Matplotlib
- scikit-learn

Install dependencies with:

    pip install -r requirements.txt

## Running the Project

1. Download the dataset using the instructions in `Data/README.md`.
2. Place the CSV file in the `Data/` directory.
3. Open `Notebook/Machine-Learning-Ecommerce.ipynb`.
4. Run the notebook using a Python environment containing the required dependencies.