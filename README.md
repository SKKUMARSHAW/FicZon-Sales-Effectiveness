# FicZon Sales Effectiveness Analysis

## Project Overview

This project focuses on improving sales effectiveness for FicZon Inc. through exploratory data analysis and machine learning-based lead classification.

The objective is to categorize sales leads into High Potential and Low Potential groups to support sales prioritization and resource allocation.

## Business Objectives

- Identify factors associated with sales lead quality.
- Analyze lead sources, product categories and sales agents.
- Develop a binary classification model for lead prioritization.
- Reduce missed High Potential leads.
- Provide actionable business recommendations.

## Tools and Technologies

- Python
- MySQL
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab

## Dataset Overview

| Parameter | Details |
|---|---|
| Original Records | 7,422 |
| Cleaned Records | 7,420 |
| Original Features | 9 columns |
| Selected Input Features | 8 |
| Problem Type | Binary Classification |
| Data Source | MySQL |

## Project Workflow

1. Business Understanding
2. Data Extraction and Loading
3. Data Quality Assessment and Cleaning
4. Target Variable Creation
5. Exploratory Data Analysis
6. Feature Engineering and Selection
7. Data Preprocessing
8. Baseline Model Development
9. Class Imbalance Handling
10. Hyperparameter Tuning
11. Threshold Optimization
12. Final Model Evaluation
13. Model Interpretation
14. Business Recommendations

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Gradient Boosting
- Support Vector Machine

## Final Model Performance

| Metric | Result |
|---|---:|
| Selected Model | Logistic Regression |
| Classification Threshold | 0.45 |
| Accuracy | 65.50% |
| Precision | 46.47% |
| Recall | 79.85% |
| F1 Score | 0.5875 |
| F2 Score | 0.6982 |
| Balanced Accuracy | 69.49% |

Logistic Regression was selected based on cross-validation performance, validation F1 Score, recall and interpretability.

The selected threshold prioritizes identifying High Potential leads while acknowledging the trade-off between precision and recall.

## Key Business Insights

- Customer referrals and existing clients demonstrated positive associations with lead quality.
- Product ID 15 generated substantial lead volume but relatively low lead quality.
- Lead source, product category and sales agent were prominent factors in model interpretation.
- Automated lead prioritization can support more informed sales follow-up decisions.

## Challenges Addressed

- Missing values and duplicate records
- Categorical feature preprocessing
- Class imbalance
- Model overfitting
- Precision-recall trade-off
- Preprocessing-related data leakage prevention

## Limitations and Future Improvements

- Improve prediction precision using additional customer engagement features.
- Validate the target definition with business stakeholders.
- Investigate customer overlap across training and testing datasets.
- Confirm feature availability at prediction time.
- Perform chronological validation using recent data.
- Optimize the classification threshold using actual business costs.

## Dataset Availability

The original dataset was obtained from a MySQL database provided for academic project purposes.

Due to data privacy and confidentiality considerations, the original dataset and database credentials are not included in this repository.

The notebook contains the analytical methodology, visualizations, model evaluation results and business recommendations for reference.

## Conclusion

The project demonstrates an end-to-end machine learning approach to sales lead classification and business analysis. The final model serves as a decision-support tool for lead prioritization rather than an automatic lead rejection system.

## Author

Subham Kumar Shaw

Aspiring Data Analyst | Data Science | Python | SQL | Machine Learning
