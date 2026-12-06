# Prediction of milk production of dairy cows
## Project I7
## Team: Sofia Bala, Aleksandra Semtsova

### Dataset 1 (SIZE  23.2 MB): 
Training dataset containing historical cow calvings from 2021 to 2024 with herd metrics, previous lactation records, genetic values and 305 - day cumulative yield targets.
### Dataset 2 (SIZE 5.12 MB): 
Test dataset containing calvings from 2025 with identical features for evaluating model performance under time-based shift conditions. 
### Goal 1: 
Predict a dairy cow’s total 305-day milk yield (target_milk_305_kg) at calving time using historical herd data, cow demography, previous lactation metrics, and genetic evaluation indices. 
### Goal 2:
Investigate which factors have the greatest influence on dairy cow productivity. 
### Goal 3:
Identify the regression model that provides the most accurate predictions of dairy cow milk production.
### Links:
The data is private and is the property of Eesti Põllumajandusloomade Jõudluskontrolli AS.

---

### Data Preparation
* **Dataset size:** In total, the dataset has **381,119 rows** and **23 features** that we use for prediction.
* **Missing values:** Some cows are having their first calving, so they do not have data from previous lactations. Instead of deleting these rows, we filled missing values with the median and added indicator flags so the model knows it is a first-time cow.
* **Train/Validation/Test Split:** Because average milk production grows every year, we split the data by time instead of randomly.
* **Train:** 2021-2024 (2021-2023 used for training, 2024 for validation)
* **Validation:** 2024
* **Test:** 2025

---

### Homework 10 Results
So far, we tested a simple baseline (predicting the median yield for all cows) and our first real model, **Ridge Regression**. We measure accuracy using **MAE** (average error in kilograms) and **$R^2$** (the proportion of variation in milk yield explained by the model).

|Model|MAE (kg)|$R^2$|Result|
|:---|:---:|:---:|:---|
| **Median Baseline**|2212|-0.05|Misses the real milk yield by about 2.2 tons on average.|
| **Ridge Regression** |1364|0.55| Reduces the average error by **38%** and explains 55% of variance.|

---

### Next Steps
* Test non-linear models like **Random Forest**.
* Check feature importance to find out which factors affect a cow's milk yield the most.
* Create clear charts and summarise our findings for the final project poster by 7 December at 12:00.

---
### Contents of the repository

* **Ridge Regression**  
code and explanation: RidgeRegression.ipynb, RidgeRegressionCodeExplanatory.md  
* **Ridge Regression with KNN residual correction**:  
code and explanation: Ridge_ft_KNN.ipynb, Ridge_ft_Knn_CodeExplanatory.md  
* **Random Forest**  
code: predictingMilk.ipynb  
The files can be run independently of each other.









