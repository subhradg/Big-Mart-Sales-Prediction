# Big-Mart-Sales-Prediction

## Sales Prediction for Big Mart Outlets
The data scientists at BigMart have collected 2013 sales data for 1559 products across 10 stores in different cities. Also, certain attributes of each product and store have been defined. The aim is to build a predictive model and predict the sales of each product at a particular outlet.

Using this model, BigMart will try to understand the properties of products and outlets which play a key role in increasing sales.

Please note that the data may have missing values as some stores might not report all the data due to technical glitches. Hence, it will be required to treat them accordingly. 

## Problem Solution

Explore the data for both train and test and check for missing, outliers etc. Get insights on the target and exploratory variables by doing an EDA and a univariate analysis. Impute the missing columns with mean by item identifier. Engineer some of the features based on their values and bivariate analysis with the target. Group or combine categories which makes sense and create new grouped features. Select the important features for the model. Visualize the data (read through it and build some scatter, bar plots for linearity). Build the model with different algorithms starting with the simplest Linear Regression and moving up to more complex models such as XGBoost, CatBoost, LightGBM, Deep Neural networks. Evaluate the performance of each algorithm. Also ensemble 2-3 of them and evaluate the new performance. Choose the best model and deploy it on all the test data.

1. Replaced the missing and zero values, identified outliers, feature selection and normalization - for both train and test data.
2. Visualised the data, both univariate and bivariate, and created the required features after modifying and grouping.
3. Split the train data in training and validation data randomly with 80-20 split.
4. Built the models from simple Linear Regression, Ridge Regression to XGBoost, Catboost, LightGBM and Neural Networks.
5. Calculated the Root Mean Squared Error (RMSE) for training and validation, predicted the sales on test and cross validated the scores.
6. Scored the different machine learning models on the provided test data and exported to separate csv files which are in the folders.
