# House Price Prediction Advanced Regression Techniques

![House Price Prediction Dataset](excelimage/excel.png)

## Introduction

This project is to predict house prices using machine learning regression techniques based on house features such as area, quality, location, and number of rooms and other property- related attributes. The project aims to analyse housing data, build predictive models, and compare model performance to improve prediction accuracy.

## Skill Showcased

 **Data Preprocessing :** Performed data cleaning, handling missing values, encoding categorical variables, and feature scaling to prepare the dataset for modeling.
 
 **Exploratory Data Analysis (EDA) :**
Analyzed the dataset to identify patterns, relationships, and important trends affecting house prices.

**Machine Learning :**
Built and evaluated regression models to predict house prices using training and testing data.

**Data Visualization :**
Created interactive dashboards using Power BI to visualize key insights and trends.

**Tools & Technologies :**
Used Google Colab, Excel, Power BI, and Python libraries for project implementation.

## Project Workflow in Google Colab

**Uploading Files in Google Colab :**
	This code opens a file upload dialog in Google Colab, allowing you to manually upload files from your local system into the notebook environment.
    
**Loading Dataset using Pandas :**
	This code reads the CSV file named train.csv into a Pandas DataFrame and displays the first 5 rows using df.head() to quickly preview the data.
    
**Selecting Relevant Features (Column Filtering) :**
	This code keeps only the specified columns from the dataset to focus on important features for further analysis or model building.

**Checking Missing Values in Dataset :**
	This code counts the number of missing (null) values in each column of the DataFrame to identify data cleaning requirements.

**One-Hot Encoding of Categorical Variables :**
	This code converts categorical columns into numerical form using one-hot encoding, while dropping the first category to avoid multicollinearity.

**Splitting Features and Target Variable :**
	This code separates the dataset into input features (X) and the target variable (y) for training a machine learning model.

**Feature Scaling using Standardization :**
	This code standardizes the input features so that they have zero mean and unit variance, improving model performance and training stability.

**Splitting Data into Training and Testing Sets :**
	This code divides the dataset into training and testing parts so the model can be trained on one portion and evaluated on unseen data.

**Training and Predicting using Linear Regression :**
	This code creates a Linear Regression model, trains it using the training data, and then predicts house prices for the test dataset.

**Model Evaluation using R² Score :**
	This code calculates the R-squared score to measure how well the Linear Regression model explains the variation in the target variable.
**Ridge Regression Model Evaluation (R² Score) :**
	This code calculates the R² score for the Ridge Regression predictions to measure how well the model fits the test data.

**Lasso Regression Model Training and Prediction :**
	This code trains a Lasso Regression model using L1 regularization and predicts house prices on the test data while also helping in feature selection.

**Lasso Regression Model Evaluation (R² Score) :**
	This code computes the R² score for Lasso Regression predictions to evaluate how well the model explains the variation in the target values.

**Training Gradient Boosting Regressor Model :**
	This code trains a Gradient Boosting Regressor model and uses it to predict house prices by combining multiple weak decision trees to improve accuracy.

**Gradient Boosting Model Evaluation (R² Score) :**
	This code calculates the R² score for the Gradient Boosting Regressor to measure how accurately the model predicts house prices.

**Setting Ridge Regression with Higher Regularization :**
	This code initializes a Ridge Regression model with a higher alpha value (10) to apply stronger L2 regularization and reduce overfitting.
**Comparing Model Performance using R² Score :**
	This code prints the R² scores of different regression models to compare their performance and identify the best model for prediction.

**Visualizing Actual vs Predicted Values (Linear Regression) :**
	This code creates a scatter plot to compare actual house prices with predicted values from the Linear Regression model to visualize model accuracy.

**Visualizing Distribution of Target Variable (Histogram) :**
	This code plots a histogram of house prices (SalePrice) to understand how the target variable is distributed across the dataset. 

## Google Colab Overview

**Google Colab NoteBook :**

[Open in Google Colab ](https://colab.research.google.com/drive/1YOLihc6d5YrUFjQdp38Pf_Liue2K7uHm?usp=sharing)

**Google Colab ScreenShot :**

![Google Colab Screenshot](googlecolabimages/page1.png) 
![Google Colab Screenshot](googlecolabimages/page2.png)
![Google Colab Screenshot](googlecolabimages/page3.png)
![Google Colab Screenshot](googlecolabimages/page4.png)
![Google Colab Screenshot](googlecolabimages/page5.png)
![Google Colab Screenshot](googlecolabimages/page6.png)
![Google Colab Screenshot](googlecolabimages/page7.png)

## Project Workflow in Power BI Dashboard 

This dashboard was created to analyze and visualize house price data using Power BI. It helps users understand property prices, neighborhood trends, and relationships between different housing features through interactive visualizations.

**Dashboard Title :**
A text box was used to create the heading “House Price Prediction Dashboard” to clearly represent the purpose of the dashboard.
**Slicer – Neighborhood Filter :**
A slicer was added for Neighborhood selection.
This allows users to filter the dashboard and view house price details for specific neighborhoods interactively.

**KPI Cards :**
Four KPI cards were created to display important house price statistics

**Total Houses :**
Shows the total number of houses available in the dataset.
Average House Price
Displays the average selling price of all houses.

**Maximum House Price :**
Represents the highest house price in the dataset.

**Minimum House Price :**
Represents the lowest house price in the dataset.

**Charts and Visualizations :**

+ **Scatter Chart –** Lot Area vs Sale Price
Used to analyze the relationship between Lot Area and Sale Price.
Helps identify how property size affects house prices.
+ **Clustered Bar Chart –** Average Sale Price by Neighborhood
Displays the average sale price for each neighborhood.
Helps compare house prices across different locations.
+ **Area Chart –** Count of Sale Price Overall
Shows the overall distribution and count of sale prices in the dataset.
+ **Line Chart –** Count of Sale Price by Year Built
Visualizes the number of houses sold based on the Year Built feature.
Helps understand housing trends over different construction years.

**Dashboard Design and Styling :**

+ Rectangle shapes were used as background containers for cards and charts to improve dashboard appearance and organization.
+ Additional styling and formatting were applied in Power BI Desktop to create a clean and professional dashboard design.

**Features of the Dashboard :**

+ Interactive filtering using slicers
+ Easy-to-understand visual analytics
+ Comparison of house prices across neighborhoods
+ Identification of pricing trends and patterns
+ Professional and user-friendly dashboard design

## Power BI Dashboard Overview :

![power bi dashboard screenshot](powerbiimage/powerbi.png)

## Conclusion

This project was developed using Microsoft Excel, Google Colaboratory, and Microsoft Power BI to analyze and visualize house price data effectively. Excel was used for understanding and organizing the dataset, Google Colab was used for data analysis and preprocessing, and Power BI was used to create an interactive dashboard. The project helps in understanding house price trends, neighborhood comparisons, and property insights through clear visualizations and user-friendly design.