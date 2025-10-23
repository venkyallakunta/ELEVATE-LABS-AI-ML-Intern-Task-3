# ELEVATE-LABS-AI-ML-Intern-Task-3
# Import all libraries
# import numpy as np ; import pandas as pd ; import seaborn as sns ; import matplotlib.pyplot as plt
# Step-1: Import and preprocess the dataset.
# load the data set from csv file ( data=pd.read_csv(r' '))
# to print rows and columns in a datset use data.shape [function]
# to print statistical values mean,mode,median and also calcuate 25%,50%,75% of the dataset use ( data.describe())
# to check null values and print null values use (data.isna().sum)
# to drop null values we can use(data.dropna())
# Divide dependent and independent variabels 
# Depenedent (X): data['Area']
# Independent (Y): data['Price']
# Step-2: Split data into train-test sets
# "We split the dataset into training and testing sets to evaluate the model performance.
# For example, an 80:20 split uses 80% of data for training and 20% for testing.
# Similarly, a 70:30 split uses 70% for training and 30% for testing.
# from sklearn.model_selection import train_test_split
# x_train,y_train,x_test,y_test=train_test_split(x,y,test_size=0.2,random_state=42)
# Step-3: Fit a Linear Regression model using sklearn.linear_model.
# from sklearn.linear_model import LinearRegression
# model=LinearRegression()
# model.fit(x_train,y_train)
# We use LinearRegression() from sklearn.linear_model to initialize the model.
# The model is then trained using fit() function, which calculates the best-fitting line by minimizing the difference between the predicted and actual house prices in the training set.
# “After training the Linear Regression model, we need to check how well it performs on unseen data.
# Model evaluation is done using the test set, which the model has never seen before.
# We use the following evaluation metrics:
# Mean Absolute Error (MAE): Average absolute difference between actual and predicted prices. Smaller is better.
# Mean Squared Error (MSE): Average squared difference between actual and predicted prices. Penalizes larger errors.
# R² Score (Coefficient of Determination): Measures how well the model explains the variance in the target variable. Closer to 1 means better fit.
# These metrics help us understand the accuracy and reliability of our model before making predictions in real scenarios.”
# “In this step, we visualize the relationship between the independent variable(s) and the target variable using a scatter plot.
# The regression line represents the predictions of our Linear Regression model.
# By plotting the actual data points and the predicted line, we can see how well the model fits the data.
# We also interpret the model coefficients:
# Coefficient (b₁): Shows how much the target variable (price) changes for every 1 unit increase in the independent variable (area).
# Intercept (b₀): Represents the predicted price when all independent variables are 0.
# This step helps us understand the impact of each feature on the house price.”
