# Data Cleaning & Missing Value Handling

## Overview

This project focuses on cleaning and preprocessing a dataset (Titanic dataset) using Python. The goal is to handle missing values, remove noise, and prepare the data for analysis or machine learning.

*******************************************************************************************************

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Steps Performed

1. **Loaded Dataset**

   * Imported the dataset using Pandas.

2. **Checked Missing Values**

   * Used `.isnull().sum()` to identify missing data.

3. **Visualized Missing Data**

   * Used heatmap (Seaborn) to understand missing value distribution.

4. **Handled Missing Values**

   * Numerical columns filled with **mean**
   * Categorical columns filled with **mode**
   * Used `SimpleImputer` for automated handling

5. **Outlier Detection & Removal**

   * Used boxplot and IQR method to detect and remove outliers.

6. **Data Verification**

   * Checked dataset again to ensure no missing values remain.

7. **Saved Cleaned Data**

   * Exported final dataset as `cleaned_data.csv`

---

## Output

* Cleaned dataset file: `cleaned_data.csv`
* Python script: `cleaning.py`

******************************************************************************************************************

## Outcome

The dataset is now clean, consistent, and ready for further analysis or machine learning tasks.

---
