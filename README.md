# Diabetes Prediction Using Machine Learning

## Project Overview

This project focuses on developing a machine learning classification model to predict the likelihood of diabetes based on selected demographic and health-related attributes.

The work was carried out as part of an internship and involved the complete machine learning workflow, starting from data exploration and preprocessing to model training, performance evaluation, and hyperparameter tuning.

The primary objective was to compare different classification algorithms and identify a model with good predictive performance.

## Dataset Description

The dataset initially contained **100,000 records and 9 columns**. It included the following attributes:

- Gender
- Age
- Hypertension
- Heart disease
- Smoking history
- Body Mass Index (BMI)
- HbA1c level
- Blood glucose level
- Diabetes (target variable)

The target variable indicates whether an individual belongs to the diabetes or non-diabetes class.

After removing duplicate records, the dataset contained **96,146 records**.

## Methodology

The project followed a systematic machine learning workflow.

### 1. Data Exploration and Understanding

- Loaded the dataset using Pandas.
- Examined the dataset structure, dimensions, data types and statistical summary.
- Checked for missing values and duplicate records.
- Removed 3,854 duplicate records.
- Used a correlation heatmap to examine relationships among numerical variables.

### 2. Feature Selection

The dataset was divided into:

- **Input features (X):** Eight demographic and health-related attributes.
- **Target variable (y):** Diabetes.

### 3. Data Preprocessing

The categorical and numerical features were handled separately.

- **One-Hot Encoding:** Applied to categorical variables such as gender and smoking history.
- **Standard Scaling:** Applied to numerical variables to bring them to a comparable scale.
- **ColumnTransformer:** Used to combine the preprocessing operations.

### 4. Training and Testing

The processed dataset was divided into training and testing sets using an 80:20 split.

- Training set: 76,916 records
- Testing set: 19,230 records
- Random state: 42

### 5. Model Development and Comparison

Three supervised machine learning classification algorithms were implemented and evaluated:

- Decision Tree Classifier
- Logistic Regression
- Random Forest Classifier

The models were trained using the training dataset and evaluated on the same held-out test dataset.

The evaluation included accuracy, confusion matrices, precision, recall and F1-score.

### 6. Hyperparameter Tuning

RandomizedSearchCV was used to optimise the Random Forest Classifier.

The hyperparameters explored included:

- Number of estimators (`n_estimators`)
- Maximum depth (`max_depth`)
- Maximum features (`max_features`)
- Minimum samples required for splitting (`min_samples_split`)

The selected parameter combination was:

- `n_estimators = 1000`
- `max_depth = 15`
- `max_features = 7`
- `min_samples_split = 8`

The tuned model was subsequently evaluated on the test dataset.

## Results and Performance Analysis

### Model Comparison

The following table summarises the test performance of the classification models.

| Classification Model | Test Accuracy |
|---|---:|
| Decision Tree | 94.89% |
| Logistic Regression | 95.72% |
| Random Forest | 96.81% |
| Tuned Random Forest | **97.06%** |

The tuned Random Forest achieved the highest overall test accuracy among the evaluated models.

### Performance of the Tuned Random Forest

The final model produced the following classification results:

| Metric | Non-Diabetes (Class 0) | Diabetes (Class 1) |
|---|---:|---:|
| Precision | 0.97 | 0.98 |
| Recall | 1.00 | 0.68 |
| F1-score | 0.98 | 0.81 |

**Overall test accuracy: 97.06%**

The confusion matrix was:

| | Predicted Non-Diabetes | Predicted Diabetes |
|---|---:|---:|
| Actual Non-Diabetes | 17,490 | 19 |
| Actual Diabetes | 547 | 1,174 |

### Interpretation

The tuned Random Forest demonstrated high overall accuracy and precision. However, its recall for the diabetes class was 68%, indicating that some individuals belonging to the diabetes class were not correctly identified.

This highlights the importance of evaluating multiple performance metrics rather than relying on accuracy alone, particularly when working with an imbalanced medical dataset.

## Technologies and Libraries Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Repository Contents

- `Diabetes_Prediction.ipynb` – Complete Jupyter Notebook containing data exploration, preprocessing, model implementation, evaluation and hyperparameter tuning.
- `README.md` – Project documentation.

## How to Run the Project

1. Open the notebook using the **Open in Colab** link available in the repository.
2. Upload the required `diabetes.csv` dataset to the Colab environment.
3. Execute the notebook cells sequentially.
4. Observe the model comparison, evaluation metrics and final results.

## Conclusion

This project provided practical experience in applying supervised machine learning techniques to a diabetes prediction problem.

The comparison of three classification algorithms, followed by RandomizedSearchCV-based hyperparameter tuning, demonstrated an improvement in overall predictive accuracy.

The final tuned Random Forest achieved 97.06% accuracy on the held-out test dataset. The difference between overall accuracy and diabetes-class recall also emphasised the need for careful model evaluation in healthcare-related classification problems.

**Disclaimer:** This project is intended for educational and machine learning research purposes only. It is not a clinically validated diagnostic system and should not be used for medical decision-making.
