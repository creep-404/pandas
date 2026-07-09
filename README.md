# Pandas Data Analysis Assignment

## Overview

This project demonstrates basic data analysis and visualization using the Pandas, Matplotlib, and Seaborn libraries. The analysis is performed on an insurance dataset to explore customer information, identify data patterns, and visualize relationships between different variables.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset contains insurance customer information with the following features:

- Age
- Sex
- BMI (Body Mass Index)
- Number of Children
- Smoker Status
- Region
- Insurance Expenses

## Tasks Performed

### 1. Dataset Loading
- Loaded the insurance dataset using Pandas.
- Displayed the first 10 records.

### 2. Data Exploration
- Checked dataset shape.
- Displayed column names and data types.
- Generated descriptive statistics for numerical columns.

### 3. Missing Value Analysis
- Identified null values in each column.
- Verified dataset completeness.

### 4. Feature Classification
- Identified numerical and categorical features.
- Displayed them separately.

### 5. Distribution Analysis
Created distribution plots for:
- Age
- BMI
- Children
- Insurance Expenses

### 6. Categorical Analysis
Generated count plots for:
- Sex
- Smoker Status
- Region

### 7. Correlation Analysis
- Calculated correlation among numerical variables.
- Visualized the correlation matrix using a heatmap.

### 8. Statistical Analysis
Computed:
- Average insurance expenses
- Maximum expenses
- Minimum expenses
- Average expenses grouped by smoker status

### 9. Comparative Visualization
Created boxplots to compare:
- Expenses by smoker status
- Expenses by gender

### 10. Summary
Provided observations based on statistical analysis and visualizations, including:
- Average age and BMI
- Impact of smoking on insurance expenses
- Region with the highest number of customers
- Key insights from the dataset

## Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

## Learning Outcomes

- Data loading using Pandas
- Data exploration and preprocessing
- Statistical analysis
- Data visualization
- Correlation analysis
- Grouping and aggregation
- Interpretation of analytical results

## Author

Created for learning and practicing data analysis using Python.