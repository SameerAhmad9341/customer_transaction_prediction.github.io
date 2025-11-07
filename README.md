# customer_transaction_prediction.github.io

### Machine Learning Models
The project implements and compares **seven** different classification algorithms[file:1]:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier

## Project Workflow

### 1. Data Loading and Exploration
- Dataset loaded from `train(1).csv`
- Initial exploratory data analysis (EDA)
- Statistical summary and data distribution analysis[file:1]

### 2. Data Preprocessing
- Feature scaling and standardization applied to all 200 features[file:1]
- Data normalization to ensure consistent feature ranges
- Train-test split for model validation

### 3. Feature Engineering
- Correlation analysis between features and target variable[file:1]
- Feature importance evaluation
- Identification of key predictive variables

### 4. Model Training
All seven models were trained on the preprocessed dataset with standardized hyperparameters[file:1].

### 5. Model Evaluation
Models were evaluated using multiple metrics to ensure comprehensive performance assessment[file:1]:
- F1 Score
- Accuracy Score
- Precision Score
- Recall Score

## Model Performance Comparison

| Model | F1 Score | Accuracy | Precision | Recall |
|-------|----------|----------|-----------|--------|
| Random Forest | **0.9651** | **0.9660** | **0.9893** | 0.9421 |
| Support Vector Machine | 0.9512 | 0.9513 | 0.9516 | **0.9508** |
| XGBoost | 0.8937 | 0.8946 | 0.9002 | 0.8872 |
| Gradient Boosting | 0.8345 | 0.8360 | 0.8415 | 0.8276 |
| Logistic Regression | 0.8006 | 0.7989 | 0.7929 | 0.8084 |
| Decision Tree | 0.7796 | 0.7697 | 0.7465 | 0.8158 |
| KNN | 0.6671 | 0.5017 | 0.5005 | 1.0000 |

[file:1]

### Best Performing Model
**Random Forest Classifier** achieved the highest overall performance with:
- Accuracy: 96.60%
- F1 Score: 96.51%
- Precision: 98.93%
- Recall: 94.21%

This makes it the recommended model for deployment[file:1].

## Key Insights

1. **Feature Correlations**: The features show minimal multicollinearity, with most correlations close to zero[file:1]
2. **Class Imbalance**: The dataset exhibits class imbalance with only ~10% positive cases, which was addressed through appropriate model selection[file:1]
3. **Model Selection**: Ensemble methods (Random Forest, SVM, XGBoost) significantly outperformed simpler models[file:1]
4. **Standardization Impact**: Feature scaling was crucial for SVM and KNN performance[file:1]

## Installation and Usage

### Prerequisites
