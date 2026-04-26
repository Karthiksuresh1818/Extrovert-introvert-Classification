Objective of the project

The objective of this project is to analyze personality traits using supervised machine learning and evaluate different classification models to identify the most accurate approach for personality prediction.

 Dataset
Dataset: MIES (Moral Identity Experiment Scale)
Source: OpenPsychometrics
Size: ~10,000+ responses
Features: 91 survey questions (Q1A–Q91A)
Format: Likert scale (1–5)
Target Variable:
Introvert
Ambivert
Extrovert
  Methodology
 Data Preprocessing
Removed irrelevant columns (e.g., country, elapsed time)
Label encoding for categorical variables
Feature scaling using standardization
 Feature Engineering
Correlation filtering (removed features with correlation > 0.90)
ANOVA F-test for feature selection
SMOTE to handle class imbalance
 Models Implemented
Decision Tree
Random Forest
Logistic Regression
Support Vector Machine (SVM)
K-Nearest Neighbors (KNN)
Linear Discriminant Analysis (LDA)
 Model Optimization
Hyperparameter tuning using GridSearchCV
Cross-validation techniques:
K-Fold Cross Validation
Stratified Sampling
Leave-One-Out (LOO)
 Results
Best Model: Random Forest
Accuracy: ~80%
Improved performance using SMOTE
Feature selection reduced noise and improved efficiency
Evaluation Metrics
 Accuracy
Confusion Matrix
ROC Curve
AUC Score
 Applications
Mental health and behavioral analysis
Recruitment and team building
Personalized education systems
Targeted marketing
 Tech Stack
Python
Scikit-learn
Pandas
NumPy
Matplotlib / Seaborn