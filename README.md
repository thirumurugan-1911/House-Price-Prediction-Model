# House Price Prediction Model

A simple, beginner-friendly **House Price Prediction** project built with Python and **Linear Regression** in a Jupyter Notebook. This project (Mini Project 2) is hosted on GitHub.

**GitHub Repository:** `<paste your repository link here>`

## Overview

The notebook lets you upload your own house price CSV file, prepares the data, trains a Linear Regression model, predicts prices, evaluates the model with the R² score, and plots predicted vs actual prices.

No dataset is included, generated, or downloaded by the notebook. It works with the CSV file you provide.

## Tasks Implemented

| Task | Description |
|------|-------------|
| Task 1 | Train a Linear Regression model using Scikit-learn |
| Task 2 | Predict house prices on the test dataset |
| Task 3 | Evaluate the model using the R² score |
| Task 4 | Plot predicted vs actual house prices (scatter plot with a perfect-prediction line) |

## Features

- Dataset upload for both **Google Colab** (`files.upload()`) and **local Jupyter Notebook** (file path input)
- Automatic detection of the price (target) column, with an option to enter it manually
- Missing values handled with median (numerical) and mode (categorical)
- Duplicate removal and One-Hot Encoding of categorical features
- Scikit-learn `Pipeline` to prevent data leakage
- Clear error messages for missing files, invalid target columns, and insufficient data

## Project Structure

```
.
├── House_Price_Prediction_Model.ipynb
└── README.md
```

## Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

Install them with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

### Local Jupyter Notebook

1. Clone the repository:
   ```bash
   git clone <your-repository-link>
   cd <repository-folder>
   ```
2. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook House_Price_Prediction_Model.ipynb
   ```
3. Run all cells. When asked, enter the path to your house price CSV file (for example `houses.csv`).

### Google Colab

1. Upload `House_Price_Prediction_Model.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Run all cells. When the upload box appears, choose your house price CSV file.

## Dataset Requirements

- File format: CSV
- Must contain a numeric house price column (e.g. `Price`, `SalePrice`, `MEDV`) and at least one feature column
- At least 10 usable rows

## Output

- Model training confirmation with training and testing record counts
- Table of actual vs predicted prices
- R² score with a plain-English interpretation
- Predicted vs actual scatter plot

## Author

`Thirumurugan B`
