# Titanic Data Cleaning Project

## Project Overview

This project focuses on cleaning and preprocessing the Titanic dataset to make it analysis-ready. Various data quality issues such as missing values, column formatting inconsistencies, and outliers were identified and handled.

## Dataset

Dataset: Titanic Dataset (Kaggle)

Files:

* train.csv (raw dataset)
* titanic_cleaned.csv (cleaned dataset)

## Tools Used

* Python
* Pandas
* NumPy
* Jupyter Notebook

## Data Cleaning Steps

### 1. Dataset Inspection

The dataset was loaded and inspected using:

* head()
* info()
* describe()

### 2. Duplicate Detection

Duplicate rows were checked using:

```python
df.duplicated().sum()
```

Result:

* No duplicate records were found.

### 3. Missing Value Treatment

Missing values identified:

* Age: 177
* Cabin: 687
* Embarked: 2

Actions performed:

* Filled Age with median value.
* Filled Embarked with mode value.
* Removed Cabin column due to excessive missing values.

### 4. Standardization

Column names were converted to lowercase for consistency.

### 5. Data Type Verification

All columns were checked to ensure appropriate data types.

### 6. Outlier Detection and Treatment

Outliers in the fare column were identified using the Interquartile Range (IQR) method.

Results:

* Outliers detected: 116
* Dataset size before cleaning: 891 rows
* Dataset size after cleaning: 775 rows
* Remaining outliers: 0

### 7. Export

The cleaned dataset was exported as:

```text
titanic_cleaned.csv
```

## Conclusion

The dataset was successfully cleaned by handling missing values, removing unnecessary columns, standardizing column names, and treating outliers. The cleaned dataset is now suitable for analysis and machine learning applications.

## Author

Hemanth B R
