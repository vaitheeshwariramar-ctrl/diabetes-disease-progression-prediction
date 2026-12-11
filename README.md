# diabetes-disease-progression-prediction
A Machine Learning project that predicts diabetes disease progression scores using Linear Regression and the Scikit-learn Diabetes Dataset.

Project Overview

This project uses Machine Learning to predict diabetes disease progression scores based on baseline health measurements.

The model is developed using the Scikit-learn Diabetes Dataset and the Linear Regression algorithm. The main objective is to understand how machine learning can analyze health-related data and predict disease progression scores.

Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

Dataset

The project uses the built-in Scikit-learn Diabetes Dataset.

* Total Samples: 442
* Input Features: 10
* Target Variable: Disease Progression Score

Features

* Age
* Sex
* BMI
* Blood Pressure (BP)
* S1 to S6 (Blood Serum Measurements)

Project Workflow

1. Load the Diabetes Dataset.
2. Perform Exploratory Data Analysis (EDA).
3. Analyze feature correlations.
4. Split the dataset into training and testing sets.
5. Train a Linear Regression model.
6. Evaluate model performance using R², MAE, and RMSE.
7. Identify the most influential features.
8. Compare actual and predicted values.

Machine Learning Algorithm

Linear Regression

Linear Regression is used to identify the relationship between input health measurements and the disease progression score.

Model Evaluation

The model is evaluated using:

* R² Score
* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)

The model achieved an approximate R² score of 0.45, indicating moderate predictive performance.

Key Findings

* The dataset contains no missing values.
* Some features show moderate correlation with the target.
* BMI and certain serum measurements are influential features.
* Predictions show some deviation from actual values.

Future Improvements

* Implement Ridge and Lasso Regression.
* Experiment with tree-based algorithms.
* Apply cross-validation.
* Perform hyperparameter tuning.
* Compare different machine learning algorithms.

Conclusion

This project demonstrates the application of Machine Learning and Linear Regression for predicting diabetes disease progression scores. It provides practical experience in data preprocessing, exploratory data analysis, model training, and evaluation.

Disclaimer

This project is developed for educational and learning purposes only. It is not intended for medical diagnosis or treatment decisions.
