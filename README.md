# Retail Customer Machine Learning Project

## Project Overview

This project analyzes retail customer transaction data and applies machine learning techniques to classify purchases as high-value or low-value transactions.

## Dataset Features

* Quantity
* UnitPrice
* Country

## Data Preprocessing

* Loaded dataset using Pandas
* Encoded categorical data (Country)
* Created a target variable: High_Value_Purchase
* Split data into training and testing sets
* Applied feature scaling

## Machine Learning Models Used

1. Logistic Regression
2. Decision Tree Classifier
3. K-Nearest Neighbors (KNN)

## Evaluation Metrics

* Accuracy Score
* Confusion Matrix
* Model Comparison Graph

## Results

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 74.76%   |
| Decision Tree       | 99.997%  |
| KNN                 | 99.84%   |

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn

## Project Structure

Final_ML_Project/

* ml_project.ipynb
* customer_reatil.csv.xlsx
* accuracy_comparison.png
* confusion_matrix.png
* customer_distribution.png
* correlation_heatmap.png

## Conclusion

The project successfully compared three machine learning algorithms on retail transaction data. Decision Tree achieved the highest accuracy, followed closely by KNN, while Logistic Regression provided a baseline model for comparison.
