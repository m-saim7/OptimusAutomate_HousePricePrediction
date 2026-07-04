# House Price Prediction using Machine Learning

## Project Overview

This project builds a machine learning regression model to predict house prices using a structured housing dataset.

The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, feature selection, model training, evaluation, and visualization of predicted vs. actual house prices.

---

## Objectives

- Perform Exploratory Data Analysis (EDA)
- Handle missing values
- Detect and remove outliers
- Encode categorical variables
- Select important features
- Train multiple regression models
- Compare model performance
- Visualize predicted vs. actual prices

---

## Dataset

The project uses a structured housing dataset (`data.csv`) containing information such as:

- Price (Target Variable)
- Bedrooms
- Bathrooms
- Living Area
- Lot Area
- Floors
- Waterfront
- View
- Condition
- Year Built
- City
- State Zip
- Country

---

## Machine Learning Models

The following regression models are implemented:

- Linear Regression
- Random Forest Regressor

---

## Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## Features Implemented

- Data Cleaning
- Missing Value Handling
- Outlier Removal using IQR
- Label Encoding
- Correlation Analysis
- Feature Importance using Random Forest
- Actual vs Predicted Price Visualization

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Structure

```
OptimusAutomate_HousePricePrediction/
│
├── House_Price_Prediction_Assignment.ipynb
├── data.csv
├── README.md
└── requirements.txt
```

---

## Installation

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/YOUR_USERNAME/OptimusAutomate_HousePricePrediction.git
```

2. Navigate to the project folder.

3. Install dependencies.

```bash
pip install -r requirements.txt
```

4. Open the notebook.

```bash
jupyter notebook
```

5. Run all cells.

---

## Results

The project compares Linear Regression and Random Forest Regressor to determine which model predicts house prices more accurately based on multiple regression evaluation metrics.

---

## Author

**Muhammad Saim**

Computer Science Student

GitHub: https://github.com/m-saim7
