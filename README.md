# Machine Learning Regression & Data Preprocessing

This repository contains my hands-on work from a IBM SkillsBuild's Machine Learning Bootcamp, covering fundamental data preprocessing techniques and regression algorithms using Python and Scikit-learn.

## Topics Covered

### 1. Data Preprocessing

* Handling missing values using `SimpleImputer`
* Encoding categorical variables using `OneHotEncoder`
* Encoding target variables using `LabelEncoder`
* Splitting data into training and testing sets
* Feature scaling using `StandardScaler`

### 2. Simple Linear Regression

Built a Simple Linear Regression model to predict an employee's salary based on years of experience.

**Dataset:** Salary dataset

**Workflow:**

* Loaded and prepared the dataset using Pandas
* Split data into training and testing sets
* Trained a `LinearRegression` model
* Generated predictions on the test set
* Visualized the regression line against training and test data
* Implemented salary prediction for a user-provided number of years of experience

### 3. Multiple Linear Regression

Implemented Multiple Linear Regression to predict startup success using multiple input features.

**Dataset:** Successful Startups dataset

**Workflow:**

* Encoded categorical features using One-Hot Encoding
* Split the dataset into training and testing sets
* Trained a Multiple Linear Regression model
* Generated predictions for the test set
* Compared actual and predicted values
* Visualized model predictions against actual values

### 4. Polynomial Regression

Applied Polynomial Regression to model the relationship between fertilizer usage and corn yield.

**Dataset:** Corn Yield dataset

**Workflow:**

* Trained a Linear Regression model as a baseline
* Transformed the feature using `PolynomialFeatures` with degree 2
* Trained a Polynomial Regression model
* Compared linear and polynomial regression visually
* Used the models to make predictions for new fertilizer values

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

## Key Learning Outcomes

This project helped build practical understanding of the end-to-end regression workflow, including data preparation, categorical encoding, feature scaling, train-test splitting, model training, prediction, and visualization.
