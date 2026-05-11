# House Price Prediction Project

## Objective
The objective of this project is to predict house prices using machine learning techniques based on different property features such as area, number of bedrooms, bathrooms, floors, year built, and location.

---

## Dataset Used
Dataset Name: House Price Prediction Dataset

File Used:
`House_Price_Prediction.csv`

Features used in the project:
- Area
- Bedrooms
- Bathrooms
- Floors
- YearBuilt
- Location

Target Variable:
- Price

---

## Data Preprocessing
The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Checked for missing values.
3. Converted categorical location data into numerical values using Label Encoding.
4. Selected input features and target variable.
5. Split the dataset into training and testing sets.

---

## Model Applied
Machine Learning Model Used:

- Linear Regression

Library Used:
- Scikit-learn

---

## Evaluation Metrics
The model performance was evaluated using:

1. Mean Absolute Error (MAE)
2. Root Mean Squared Error (RMSE)

---

## Visualization
A scatter plot was created to compare:

- Actual House Prices
- Predicted House Prices

This visualization helps understand how well the model performs.

---

## Key Results and Findings
- The Linear Regression model successfully predicted house prices based on property features.
- Lower MAE and RMSE values indicate better model performance.
- Area, location, and number of bedrooms strongly affect house prices.
- The prediction graph showed that predicted values were reasonably close to actual values.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Conclusion
This project demonstrates how machine learning can be used for house price prediction using regression techniques. The model can help estimate property prices based on important housing features.