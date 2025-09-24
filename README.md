# 🏡 Ottawa Housing Price Prediction

This repository contains a full data analysis and machine learning pipeline to predict **Ottawa real estate prices**.  
The project combines **exploratory data analysis (EDA)**, **feature engineering**, and multiple ML models to better understand what drives housing costs and to assess affordability.

---

## 📂 Project Structure

- **`Project_Nov_20th.py`** → Main Python script: data cleaning, feature engineering, model training, and evaluation.  
- **`ottawa-realestate-data.csv`** → Dataset of Ottawa housing transactions.  
- **`Final Presentation.pdf`** → Slide deck summarizing results, insights, and recommendations.

---

## ⚙️ Features and Workflow

### 1) Data Preparation & Feature Engineering
- Cleaned missing values and formatted numerical/categorical features  
- Removed duplicates and irrelevant columns  
- Outlier handling to improve model stability  
- Engineered features such as property type, neighborhood, and lot characteristics  
- Encoded categorical variables and normalized numerical values for ML models  

### 2) Exploratory Data Analysis (EDA)
- Distribution of housing prices and key features  
- Correlations between predictors (e.g., bedrooms, bathrooms, lot size, neighborhood)  
- Visualizations of price differences by **house type** and **location**  
- Identification of trends in affordability and valuation gaps  

### 3) Machine Learning Models
Three supervised models were trained and evaluated:  
- **Linear Regression** – interpretable baseline model  
- **Random Forest** – robust to noise, captures non-linear patterns  
- **Gradient Boosting** – strongest predictive performance  

Performance metrics included **R²**, **MAE**, and **RMSE** to compare accuracy across models.  
Gradient Boosting achieved the **best predictive performance** overall

### 4) Results & Insights
- Gradient Boosting outperformed other models, capturing complex price patterns.  
- Key drivers of housing prices include **location, number of rooms, and lot features**.  
- The Ottawa housing market shows clear affordability concerns, with prices heavily driven by neighborhood clustering.  
- The analysis highlights **data-driven strategies** for both buyers and policymakers to understand market trends.  

---

## 📊 Visualizations
- Price distributions by property type  
- Correlation heatmaps  
- Feature importance plots (Random Forest & Gradient Boosting)  
- Actual vs predicted price scatterplots  

---

## 🛠️ Tech Stack
- **Language:** Python  
- **Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn  
- **Techniques:** Regression, Feature Engineering, Hyperparameter Tuning, Visualization  
