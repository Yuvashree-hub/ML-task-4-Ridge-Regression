# House Price Prediction using Ridge Regression

## Overview
This project builds a Ridge Regression model to predict house prices using the California Housing Dataset. Ridge Regression helps handle multicollinearity between features while improving prediction stability.

## Dataset
California Housing Dataset  
Source: Kaggle

Features used:
- median_income
- housing_median_age
- total_rooms
- total_bedrooms
- population
- households
- latitude
- longitude

Target variable:
- median_house_value

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Load the housing dataset.
2. Perform data exploration and check missing values.
3. Handle missing values in total_bedrooms.
4. Visualize feature correlations using a heatmap.
5. Select important housing features.
6. Split data into training and testing sets.
7. Normalize features using StandardScaler.
8. Train a Ridge Regression model.
9. Evaluate model performance using MSE and R² score.
10. Visualize predicted vs actual house prices.

## Model Evaluation
The model performance is evaluated using:
- Mean Squared Error (MSE)
- R² Score

These metrics help measure prediction accuracy and how well the model explains variance in housing prices.

## Example Output
Mean Squared Error: (example value)

R² Score: (example value)

