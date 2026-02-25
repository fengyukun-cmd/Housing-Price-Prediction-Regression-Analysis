# Housing Price Prediction Analysis

A complete regression modeling project demonstrating model development, evaluation, and diagnostic validation for housing price prediction.

---

## Project Overview
This project develops and evaluates multiple regression models to predict housing prices using property characteristics.  
The analysis follows a complete data science workflow, including exploratory data analysis (EDA), model development, performance comparison, and diagnostic validation.

The goal is not only to improve predictive accuracy but also to ensure that the final model produces stable and realistic predictions.

---

## Objectives
- Explore relationships between housing features and price
- Build regression models with increasing complexity
- Compare model performance using statistical metrics
- Validate model assumptions through diagnostic analysis
- Select a reliable and interpretable final model

---

## Dataset
The dataset contains housing information such as:
- Living area size
- Number of bedrooms and bathrooms
- Property grade
- Waterfront status
- Geographic location
- Other structural attributes

Target variable:
- House Price

---

## Project Workflow
1. Exploratory Data Analysis (EDA)
2. Feature Investigation
3. Model Development
4. Model Comparison
5. Residual Diagnostics
6. Model Validation (Sanity Check)
7. Final Conclusion

---

## Models Implemented
| Model | Description |
|------|------------|
| Single Feature Linear Regression | Baseline model using one predictor |
| Multiple Linear Regression | Model using multiple housing features |
| Polynomial Ridge Regression | Nonlinear model with regularization |

---

## Model Performance Comparison

| Model | Test R² | CV Mean R² |
|------|--------|-----------|
| Single Feature Linear | 0.49 | 0.49 |
| Multi Feature Linear | 0.66 | 0.66 |
| Polynomial Ridge | 0.71 | 0.74 |

The Polynomial Ridge model achieved the best balance between predictive performance and generalization stability.

---

## Diagnostic Analysis
Model reliability was evaluated using:

- Residual analysis
- Q-Q plot (normality check)
- Actual vs Predicted comparison (Final Sanity Check)

Results indicate stable prediction behavior with expected uncertainty for extremely high-priced properties.

---

## Key Insights
- Housing price shows strong relationships with living area and property grade.
- Adding multiple features significantly improves prediction accuracy.
- Nonlinear feature interactions further enhance model performance.
- High-value properties remain more difficult to predict accurately.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Project Structure

housing-price-prediction-analysis/
│
├── README.md
├── housing_price_prediction_analysis.ipynb
│
└── dataset/
       └── housing.csv

---

## Future Improvements
- Log transformation of price
- Feature engineering
- Tree-based regression models
- Hyperparameter tuning

---

## Author
Yukun Feng  
Aspiring Data Analyst | Data Analytics & Statistical Modeling