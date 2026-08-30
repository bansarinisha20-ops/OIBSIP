# Data Analytics - Level 2 Task 1: House Price Prediction

## 📌 Project Overview

This project focuses on predicting house sale prices using **Linear Regression**.

Two regression approaches were developed and compared:

1. **Original Linear Regression**
2. **Log-Transformed Linear Regression**

The goal was to build a complete machine learning workflow, evaluate both models, select the better-performing model, and generate predictions for the test dataset.

---

## 🎯 Objective

The objective of this project is to predict the **SalePrice** of houses based on the available features in the dataset.

The project demonstrates important steps in a machine learning workflow, including:

- Data preparation
- Feature separation
- Missing-value handling
- Categorical feature encoding
- Pipeline construction
- Model training
- Model evaluation
- Residual analysis
- Log transformation
- Model comparison
- Test-set prediction
- Submission file creation

---

## 📂 Dataset

The project uses the **House Prices - Advanced Regression Techniques** dataset.

### Files

- `train.csv` — Training data containing house features and the target variable `SalePrice`
- `test.csv` — Test data used to generate final predictions
- `sample_submission.csv` — Sample submission format

The target variable is:

```text
SalePrice

🔍 Feature Overview

After separating the features by data type:

* Numerical features: 36
* Categorical features: 43

The numerical and categorical features were processed separately using a preprocessing pipeline.

⸻

🧹 Data Preprocessing

Numerical Features

Missing numerical values were handled using median imputation.

SimpleImputer(strategy="median")


Median imputation was applied to numerical features before model training.

Categorical Features

Missing categorical values were handled using the most frequent value.

Categorical variables were then converted into numerical values using One-Hot Encoding.

SimpleImputer(strategy="most_frequent")
OneHotEncoder(handle_unknown="ignore")

handle_unknown="ignore" allows the model to handle categories that may appear in the test data but were not present during training.

⸻

🔄 Preprocessing Pipeline

A ColumnTransformer was used to apply the appropriate preprocessing to numerical and categorical features.

The preprocessing workflow was:

Numerical Features
        ↓
Median Imputation
        ↓
Processed Numerical Features

Categorical Features
        ↓
Most-Frequent Imputation
        ↓
One-Hot Encoding
        ↓
Processed Categorical Features

        ↓
ColumnTransformer
        ↓
Final Model Input

Using a pipeline keeps preprocessing and model training organized and reproducible.

⸻

🤖 Models

1. Original Linear Regression

A standard LinearRegression model was trained using the preprocessed features.

2. Log-Transformed Linear Regression

For the second approach, the target variable was transformed using the natural logarithm:

y_train_log = np.log(y_train)


The Linear Regression model was then trained using the log-transformed target.

Predictions from the log scale were converted back to the original house-price scale before calculating MAE and RMSE.

⸻

📊 Model Evaluation

The models were evaluated on validation data using three metrics:

MAE — Mean Absolute Error

Measures the average absolute difference between actual and predicted prices.

Lower MAE is better.

RMSE — Root Mean Squared Error

Measures prediction error while giving more weight to larger errors.

Lower RMSE is better.

R² Score

Measures how much of the variation in the target variable is explained by the model.

Higher R² is better.

⸻

📈 Model Performance

Original Linear Regression

🏆 Model Selection

The Log-Transformed Linear Regression model performed better on the validation data.

Compared with the original Linear Regression model, it achieved:

* Lower MAE
* Lower RMSE
* Higher R² Score

Therefore, the Log-Transformed Linear Regression model was selected as the final model for generating test-set predictions.

⸻

📊 Visualizations

Actual vs Predicted House Prices

This visualization compares the actual house prices with the model’s predicted prices.

Points closer to the diagonal reference line indicate predictions closer to the actual values.


Residual Plot

The residual plot shows the prediction errors against the predicted house prices.

It helps visualize the distribution of errors and identify observations with relatively large residuals.


📤 Test Predictions

After selecting the log-transformed model, predictions were generated for the test dataset.

The final predictions were saved in:

submission.csv

The submission file contains:

Id
SalePrice

DataAnalytics-L2-Task1-House-Price-Prediction/
│
├── train.csv
├── test.csv
├── sample_submission.csv
├── submission.csv
│
├── Task1_House_Price_Linear_Regression.ipynb
│
├── actual_vs_predicted.png
├── residual_plot.png
│
└── README.md


🛠️ Technologies Used

* Python
* Pandas — Data manipulation and analysis
* NumPy — Numerical operations and log transformation
* Scikit-learn — Preprocessing, pipelines, Linear Regression and evaluation metrics
* Matplotlib — Data visualization
* Jupyter Notebook — Development and analysis environment

⸻

📚 Scikit-learn Techniques Used
Pipeline
ColumnTransformer
SimpleImputer
OneHotEncoder
LinearRegression
mean_absolute_error
mean_squared_error
r2_score

💡 Key Learnings

This project helped demonstrate practical experience with:

* Preparing real-world datasets for machine learning
* Separating numerical and categorical variables
* Handling missing values
* Using median and most-frequent imputation
* Applying One-Hot Encoding
* Building preprocessing pipelines
* Using ColumnTransformer
* Training Linear Regression models
* Applying log transformation to a target variable
* Converting predictions back to the original scale
* Evaluating regression models
* Comparing multiple models
* Analyzing residuals
* Creating useful visualizations
* Generating predictions for unseen test data
* Creating a final submission CSV file

⸻

✅ Conclusion

The project successfully developed and evaluated two Linear Regression approaches for house price prediction.

The Log-Transformed Linear Regression model achieved the best validation performance with an R² score of 0.9153, MAE of 16,793.41, and RMSE of 25,490.48.

Based on these validation results, the log-transformed model was selected as the final model and used to generate predictions for the test dataset.

The final predictions were saved in submission.csv.

⸻

👩‍💻 Author

Nisha Bansari

Data Analytics & Machine Learning Projects
