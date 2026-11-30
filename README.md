# Type-2 Diabetes Machine Learning Project

## Project Overview

This project applies three machine learning tasks to a Type-2 Diabetes dataset:

- **Classification:** Predict the `Type-2 Diabetic` label.
- **Regression:** Predict the continuous `Glucose` value.
- **Clustering:** Group records using K-Means.

## Dataset

- **Name:** Type-2 Diabetes Dataset (Bangladesh)
- **Source:** Mendeley Data
- **Dataset Record:** `rn9m3zb7nt`, Version 1
- **Original Size:** 1,065 rows × 10 columns
- **Cleaned Size:** 494 rows × 10 columns
- **Final Saved Size:** 494 rows × 11 columns

### Features

- `No. of Pregnancy`
- `Age`
- `BMI`
- `BP(Systolic)`
- `BP(Diastolic)`
- `DiabetesPedigreeFunction`
- `Insulin`
- `Skin Thickness(mm)`
- `Type-2 Diabetic`
- `Glucose`

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Inspected dataset dimensions and data types.
- Checked missing values and duplicate records.
- Created histograms.
- Created a correlation heatmap.
- Used boxplots to inspect outliers.

### 2. Data Preprocessing

- Replaced missing values in `BP(Diastolic)` and `Skin Thickness(mm)` using median imputation.
- Removed duplicate rows.
- The cleaned dataset contains 494 records.
- No missing values or duplicate rows remain.
- Applied StandardScaler for feature scaling.

### 3. Classification

The target column was `Type-2 Diabetic`.

An 80/20 stratified train/test split was used.

| Model | Test Accuracy |
|---|---:|
| Logistic Regression | 87.88% |
| Decision Tree | 90.91% |

The Decision Tree achieved the higher accuracy.

### 4. Regression

- **Target:** `Glucose`
- Used Linear Regression.
- Excluded `Type-2 Diabetic` from input features.
- Applied an 80/20 train/test split.

| Metric | Result |
|---|---:|
| MSE | 3636.1568 |
| RMSE | 60.3006 |
| R² Score | 0.0188 |

The low R² score indicates weak predictive performance.

### 5. Clustering

- Applied K-Means Clustering.
- Used the Elbow Method to select the number of clusters.
- Selected K = 4.
- Evaluated clustering using the Silhouette Score.

| Result | Value |
|---|---:|
| Number of Clusters | 4 |
| Silhouette Score | 0.1518 |

### Cluster Distribution

- Cluster 0: 85 records
- Cluster 1: 121 records
- Cluster 2: 207 records
- Cluster 3: 81 records

The Silhouette Score indicates weak separation between clusters.

## Project Files

The project contains:

- `Diabetes_type.csv` – Original dataset.
- `Cleaned_Diabetes_Dataset.csv` – Cleaned dataset.
- `Type_2_Diabetes_ML_Project.ipynb` – Google Colab notebook.
- `README.md` – Project documentation.

## How to Run

1. Open the notebook using Google Colab.
2. Upload `Diabetes_type.csv`.
3. Run all notebook cells in order.
4. The notebook performs EDA, preprocessing, classification, regression, and clustering.
5. The cleaned dataset is saved as `Cleaned_Diabetes_Dataset.csv`.

## Conclusion

The project demonstrates three machine learning tasks: classification, regression, and clustering.

The Decision Tree achieved the best classification accuracy of 90.91%.

Linear Regression showed weak predictive performance, while K-Means produced four clusters with a Silhouette Score of 0.1518.

## Dataset Reference

Mendeley Data – Type-2 Diabetes Dataset (Bangladesh), Record `rn9m3zb7nt`, Version 1.

## Author

- **Student Name:** Add your name
- **Student ID:** Add your ID
- **Course:** Machine Learning (AIN3101)
- **Institution:** Badr University in Assiut – School of AI & Data Management
