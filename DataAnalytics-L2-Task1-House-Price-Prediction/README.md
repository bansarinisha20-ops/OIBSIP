# 🏠 House Price Prediction Using Linear Regression

## 📌 Project Overview

This project focuses on predicting house sale prices using the Ames Housing dataset.

The goal was to build a Linear Regression model that predicts the `SalePrice` of houses using different numerical and categorical features.

I performed exploratory data analysis, handled missing values, encoded categorical features, trained a Linear Regression model, analyzed its errors, and improved the model using a log transformation of the target variable.

---

## 🎯 Objectives

- Understand the structure of the housing dataset
- Perform exploratory data analysis
- Analyze missing values
- Identify important numerical features
- Handle numerical and categorical features
- Build a Linear Regression model
- Evaluate the model using MAE, RMSE, and R²
- Analyze prediction errors using residuals
- Apply log transformation to improve the model
- Compare model performance
- Generate predictions for the test dataset
- Create a `submission.csv` file

---

## 📂 Dataset

The project uses the Ames Housing / House Prices dataset.

### Dataset information

- Training rows: **1,460**
- Original columns: **81**
- Numerical features: **36**
- Categorical features: **43**
- Target variable: **`SalePrice`**

The `Id` column was removed from the model features because it is an identifier rather than a meaningful house characteristic.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🔎 Exploratory Data Analysis

I first explored the dataset structure, data types, missing values, and the distribution of house prices.

The target variable `SalePrice` showed a right-skewed distribution, with most houses concentrated at lower and middle price ranges and fewer houses at very high prices.

### Important numerical features

Some of the strongest correlations with `SalePrice` were:

| Feature | Correlation |
|---|---:|
| OverallQual | 0.791 |
| GrLivArea | 0.709 |
| GarageCars | 0.640 |
| GarageArea | 0.623 |
| TotalBsmtSF | 0.614 |
| 1stFlrSF | 0.606 |
| FullBath | 0.567 |
| TotRmsAbvGrd | 0.534 |
| YearBuilt | 0.523 |
| YearRemodAdd | 0.507 |

`OverallQual` and `GrLivArea` had particularly strong relationships with house prices.

---

## 🧹 Data Preprocessing

The dataset contains both numerical and categorical variables.

### Numerical Features

Missing numerical values were handled using median imputation.

```python
SimpleImputer(strategy="median")
Categorical Features

Missing categorical values were handled using the most frequent value.

Categorical variables were then converted into numerical values using One-Hot Encoding.
SimpleImputer(strategy="most_frequent")
OneHotEncoder(handle_unknown="ignore")

A ColumnTransformer was used to combine the numerical and categorical preprocessing steps.

A Scikit-learn Pipeline was used to connect preprocessing with the Linear Regression model.

⸻

📊 Model Training

The dataset was divided into:

* 80% training data
* 20% validation data

A standard Linear Regression model was first trained as a baseline.

⸻

📈 Model Evaluation

The original Linear Regression model achieved:
The model explained approximately 87.2% of the variation in house prices on the validation data.

⸻

📉 Actual vs Predicted Prices

The following visualization compares the actual house prices with the prices predicted by the Linear Regression model.

Points closer to the diagonal line represent more accurate predictions.

🔬 Residual Analysis

Residual analysis was performed to understand where the model makes errors.

The residual plot shows the difference between the actual and predicted house prices.

This analysis showed that the model had larger errors for some higher-priced houses and that the spread of errors increased at higher predicted prices.

🔄 Log Transformation

The SalePrice target variable was right-skewed, so I tested a second Linear Regression model using a log-transformed target.

The target was transformed using:
y_train_log = np.log(y_train)

After making predictions, they were converted back to the original price scale:

y_pred = np.exp(y_pred_log)

This improved the validation performance.

📚 What I Learned

Through this project, I practiced:

* Exploratory Data Analysis
* Missing-value analysis
* Correlation analysis
* Feature preparation
* Numerical and categorical preprocessing
* One-Hot Encoding
* Median and mode imputation
* ColumnTransformer
* Scikit-learn Pipelines
* Linear Regression
* Train/validation splitting
* MAE, RMSE, and R²
* Residual analysis
* Target transformation
* Model comparison
* Test-set prediction
* Creating a submission file

⸻

🚀 Future Improvements

Possible future improvements include:

* Ridge Regression
* Lasso Regression
* Elastic Net
* Cross-validation
* Hyperparameter tuning
* Feature selection
* Tree-based regression models
* Gradient boosting models

⸻

✅ Conclusion

This project demonstrates a complete machine learning workflow for house price prediction.

I started with exploratory data analysis and preprocessing, then built a baseline Linear Regression model. After analyzing the target distribution and residuals, I tested a log-transformed target.

The log-transformed Linear Regression model achieved the best validation performance with:

R²: 0.9153

It was therefore selected as the final model for generating test-set predictions.

The final predictions were saved in submission.csv.