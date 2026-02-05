Heart Disease Prediction Model — Documentation

Problem Statement

The objective of this project is to build a machine learning classification model that predicts whether a person has heart disease based on medical attributes. Early prediction of heart disease can help in timely diagnosis and treatment.

This is a supervised classification problem because:

•	We have labeled data

•	The target variable is categorical (0 or 1)

Data Collection

The dataset contains medical records of patients including physiological and clinical measurements such as age, cholesterol level, chest pain type, etc.

The dataset includes a target variable:


•	0 → No heart disease

•	1 → Heart disease present

This dataset is structured and suitable for classical machine learning algorithms.

Data Understanding

Before building a model, it is necessary to understand the dataset structure.

So I examined:

•	Number of rows and columns

•	Data types of features

•	Missing values

•	Statistical distribution of numerical features

This step ensures the dataset is clean and suitable for modeling.

Since no missing values were found, no imputation was required.

Exploratory Data Analysis (EDA)

EDA helps identify:

•	Class balance


•	Feature relationships

•	Patterns in the dataset

A count plot for target is used to verify whether the dataset is balanced.

Balanced datasets help avoid model bias toward one class.

A correlation heatmap is used to understand relationships between variables and identify highly correlated features.

EDA improves model reliability and understanding of the data.

Feature Selection

The dataset is divided into:

Independent variables (X) → input features

Dependent variable (y) → target


This separation is necessary because machine learning models learn relationships between X and y.

Train-Test Split

I splitted the dataset into:

•	Training data (80%)

•	Testing data (20%)

This ensures the model is evaluated on unseen data, which helps measure real-world performance.

stratify=y is used to maintain the same class distribution in both training and testing sets, preventing class imbalance problems.



Feature Scaling


Feature scaling is applied using StandardScaler.


This step is important because algorithms like:

•	Logistic Regression

•	SVM

•	KNN



are sensitive to feature magnitude.

Scaling ensures:

•	Faster convergence

•	Fair distance calculations

•	Improved model performance

Tree-based models like Random Forest do not require scaling.

Model Selection

Multiple algorithms were trained to compare performance.

This is important because no single algorithm works best for all datasets.

The following models were used:

1.	Logistic Regression

Used as a baseline classification model.

It works well when relationships between features and target are approximately linear.



2.	Random Forest

Random Forest is an ensemble algorithm that combines multiple decision trees.

Advantages:

•	Handles non-linear relationships

•	Reduces overfitting

•	Works well on structured datasets

This model is generally strong for tabular healthcare datasets.



3.	Support Vector Machine (SVM)

SVM finds an optimal boundary separating classes.

It works well in:

•	High-dimensional datasets

•	Complex decision boundaries

Scaling is important for SVM.



4.	K-Nearest Neighbors (KNN)

KNN classifies data based on nearest neighbors using distance metrics.

Scaling is required because distance calculations depend on feature magnitude.



Model Evaluation

Models are evaluated using accuracy score, which measures the percentage of correct predictions.

Additional evaluation methods include:

Confusion Matrix

 

Shows:

•	True Positives

•	True Negatives

•	False Positives

•	False Negatives

This helps understand classification performance beyond accuracy.

Classification Report

 

Provides:

•	Precision


•	Recall

•	F1-score

These metrics are especially important in healthcare prediction problems.





Best Model Selection

After comparing all models, the one with the highest accuracy and stable performance is selected as the final model.

In this project, Random Forest performed best due to its ability to capture non-linear relationships in medical data.

Prediction System

The trained model is used to predict heart disease for new patient data.

This demonstrates how machine learning models can be used in real-world healthcare decision support systems.

Conclusion

This project demonstrates the complete machine learning workflow:

•	Data understanding

•	Exploratory data analysis

•	Data preprocessing

•	Model training

•	Model evaluation

•	Prediction


Using multiple algorithms improves confidence in model selection and performance.

The final model can assist in heart disease prediction based on patient medical attributes.




