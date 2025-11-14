# Deliverable 2 — Regression Modeling and Performance Evaluation

## 1. Dataset Summary
This deliverable uses the **Breast Cancer Wisconsin (Diagnostic)** dataset from scikit-learn, the same dataset introduced in Deliverable 1 to ensure continuity. The dataset contains **569 records** and **30 numerical features** derived from digitized images of breast tissue samples. For the regression task, the continuous variable **`mean area`** was selected as the prediction target, while the remaining features served as predictors.

To strengthen the modeling process, additional **engineered features** were introduced, including:
- `radius_area_ratio` — capturing the proportional relationship between radius and area  
- `compactness_by_smoothness` — comparing shape compactness with tissue smoothness  

These new variables helped reveal interpretable geometric and textural relationships relevant to the target variable.

---

## 2. Modeling Process

### **Feature Engineering**
Two categories of feature engineering were applied:
1. **Manual domain-inspired features** added directly to the dataset  
2. **Transformation-based engineering** through:
   - Standardization using `StandardScaler`  
   - Nonlinear expansion via `PolynomialFeatures (degree = 2)`  

This combination enhanced the dataset’s representation of both linear and non-linear relationships.

### **Models Implemented**
Five regression models were developed and compared:

- Linear Regression  
- Ridge Regression  
- Lasso Regression  
- Polynomial (Degree 2) + Ridge  
- Polynomial (Degree 2) + Lasso  

Each model was implemented within a **scikit-learn pipeline** to ensure consistent preprocessing.

### **Validation Strategy**
A **5-fold K-Fold cross-validation** approach was used on the training set to estimate generalization performance. Final evaluation was performed on a held-out test set using:

- **R²** (coefficient of determination)  
- **MSE** (Mean Squared Error)  
- **RMSE** (Root Mean Squared Error)

Visualizations included:
- Bar chart comparing R² across all models  
- Predicted vs. actual scatter plot for the best model  
- Residual distribution histogram  

---

## 3. Evaluation Results & Key Insights

The modeling experiments revealed several important insights:

### **Model Performance**
- Regularized models (Ridge and Lasso) outperformed plain Linear Regression in both cross-validation and test evaluation, confirming the presence of **multicollinearity** in the predictors.
- The **Polynomial (degree 2) + Ridge** model achieved the **highest R²**, **lowest MSE**, and **lowest RMSE**, making it the best overall performer.
- Polynomial features successfully captured mild nonlinear relationships that the baseline models could not represent.

### **Visual Diagnostics**
- The predicted-vs-actual scatter plot for the best model showed predictions clustered closely around the diagonal, indicating high accuracy.
- The residual histogram displayed a centered, symmetric distribution, showing no major systematic bias.

### **Impact of Feature Engineering**
- The manually engineered ratio features contributed additional explanatory power by revealing shape-related patterns.
- Standardization improved optimization stability and coefficient scaling.
- Polynomial expansion enabled the model to incorporate nonlinear interactions, significantly improving predictive power when paired with regularization.

---

## 4. Challenges and How They Were Addressed

### **1. Multicollinearity**
Many original features were highly correlated.  
**Solution:** Ridge and Lasso regularization mitigated this by shrinking coefficients and stabilizing estimates.

### **2. Nonlinear Relationships**
Simple linear models struggled to capture complex patterns in the data.  
**Solution:** Polynomial feature expansion (degree 2) added interaction terms and curved functions of the inputs, allowing the model to capture nonlinearity.

### **3. Risk of Overfitting**
Polynomial features greatly increase dimensionality, increasing overfitting risk.  
**Solution:** Regularization (Ridge/Lasso) controlled model complexity and improved generalization.

---

## 5. Conclusion
This deliverable demonstrates that combining **thoughtful feature engineering**, **appropriate preprocessing**, and **regularized regression models** leads to strong predictive performance. The **Polynomial Ridge Regression model** offered the best balance of accuracy, interpretability, and generalization, making it the most effective approach for this regression task.