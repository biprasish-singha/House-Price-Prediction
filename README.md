# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts house prices using the **King County House Sales Dataset**. The objective is to analyze the factors affecting house prices, perform exploratory data analysis (EDA), engineer meaningful features, and compare the performance of multiple regression models.

The project demonstrates a complete machine learning workflow, from data preprocessing to model evaluation and comparison.

---

## 🎯 Business Problem

Accurately predicting house prices helps:

- Buyers estimate the fair market value of a property.
- Sellers determine competitive listing prices.
- Real estate agencies make data-driven pricing decisions.
- Investors identify profitable properties.

---

## 📂 Dataset

**Dataset:** King County House Sales Dataset

- **Rows:** 21,613
- **Columns:** 21
- **Target Variable:** `price`

The dataset contains information such as:

- Bedrooms
- Bathrooms
- Living Area
- Lot Area
- Waterfront
- View
- Grade
- Condition
- Construction Year
- Renovation Year
- Location
- Neighborhood Features

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost

---

## 📊 Exploratory Data Analysis

Performed:

- Missing value analysis
- Distribution analysis
- Correlation analysis
- Outlier detection
- Numerical vs categorical feature analysis

---

## ⚙️ Feature Engineering

Created additional features including:

- Living Area Ratio
- Open Area Ratio
- House Age
- Living Area Larger Than Neighbours
- Lot Area Larger Than Neighbours

---

## 🤖 Machine Learning Models

The following regression models were trained and compared:

1. Linear Regression
2. Random Forest Regressor
3. XGBoost Regressor

---

## 📈 Model Performance

| Model | MAE | RMSE | Test R² |
|-------|------:|------:|---------:|
| Linear Regression | 131,147 | 202,995 | 0.68 |
| Random Forest | 99,700 | 158,904 | 0.80 |
| XGBoost | **71,720** | **130,980** | **0.87** |

---

## 📌 Key Findings

- Living area is one of the strongest predictors of house price.
- Waterfront properties command a significant price premium.
- Construction grade positively influences house prices.
- XGBoost significantly outperformed Linear Regression by capturing complex non-linear relationships.
- Random Forest also performed substantially better than the baseline model.

---

## 🏆 Conclusion

Among all the models evaluated, **XGBoost** achieved the highest prediction accuracy with an **R² score of 0.87**, making it the best-performing model for this dataset.

---

## 🚀 Future Improvements

- Hyperparameter tuning using GridSearchCV / RandomizedSearchCV
- Cross Validation
- Additional feature engineering
- Try LightGBM and CatBoost
- Deploy the model using Streamlit or Flask

---

## 📁 Project Structure

```
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── README.md
├── requirements.txt
└── images/
```

---

## 👤 Author

**Biprasish Singha**

Aspiring Data Scientist | Python | Machine Learning | Data Analysis

GitHub: https://github.com/<your-github-username>

LinkedIn: <Your LinkedIn Profile>
