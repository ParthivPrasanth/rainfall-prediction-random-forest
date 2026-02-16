# Rainfall Prediction using Random Forest

This project builds a machine learning model to predict whether rainfall will occur based on historical weather observations from the Australian Weather dataset.

## Objective
The goal of this project is to analyze meteorological features such as humidity, temperature, pressure, and wind conditions to predict rainfall using supervised machine learning techniques.

## Dataset
The dataset is sourced from the Australian Government's Bureau of Meteorology.
The dataset contains historical weather observations  recorded across multiple Australian locations, including features such as:

- Temperature
- Humidity
- Wind Speed
- Atmospheric Pressure
- Cloud Cover
- Rainfall (Target variable)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Methodology
1. Data preprocessing and cleaning using Pandas
2. Feature selection and handling missing values
3. Train-test data split
4. Model training using Random Forest Classifier
5. Model evaluation using accuracy and classification metrics

## Results
The Random Forest model successfully captured non-linear relationships between weather features and rainfall occurrence, achieving decent prediction performance on the test dataset(Achieved an accuracy of approximately **85%**).Clearly we need more complex models to capture the complex interactions to make better predictions


