
# Superstore Sales Analysis Using Python

## Project Overview

This project is based on analyzing the Sample Superstore sales dataset using Python. The main aim is to understand the dataset, perform Exploratory Data Analysis (EDA), study important sales-related factors, and prepare the data for machine learning.

The dataset contains information about customers, orders, products, sales, discounts, quantities, and profits.

## Dataset Information

- **Dataset Name:** Sample Superstore
- **Total Records:** 9,994
- **Total Columns:** 21
- **File Format:** CSV

### Key Dataset Columns

| Column | Description |
|---|---|
| Order ID | Unique identification for each order |
| Order Date | Date of order placement |
| Ship Date | Date of product shipment |
| Customer Name | Customer details |
| Segment | Customer category |
| Country | Country name |
| City | City details |
| Region | Sales region |
| Category | Product category |
| Sub-Category | Product subcategory |
| Product Name | Product information |
| Sales | Total sales amount |
| Quantity | Number of products ordered |
| Discount | Discount offered |
| Profit | Profit earned |

## Technologies and Libraries Used

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **Pandas** – Data analysis and manipulation
- **Scikit-learn** – Machine learning data preparation
- **CSV** – Dataset storage format

## Work Completed

### 1. Dataset Loading

- Imported the Pandas library.
- Loaded the Sample Superstore CSV dataset.
- Displayed the first five rows using `head()`.

### 2. Data Exploration

- Used `info()` to examine dataset information.
- Checked the number of rows and columns using `shape`.
- Viewed column names using `columns`.
- Identified data types using `dtypes`.

### 3. Statistical Analysis

Used `describe()` to calculate statistical summaries of numerical columns.

Analyzed the following:

- Mean
- Standard Deviation
- Minimum and Maximum Values
- 25th Percentile
- 50th Percentile
- 75th Percentile

### 4. Missing Value Analysis

- Checked missing values using `isnull().sum()`.
- Examined all 21 columns.
- Confirmed that the dataset does not contain missing values.

### 5. Feature Selection

Selected two important variables for initial machine learning preparation:

- **Independent Variable (X):** Quantity
- **Dependent Variable (Y):** Sales

The purpose is to understand the connection between the number of products ordered and the sales amount.

### 6. Train-Test Splitting

Used the Scikit-learn `train_test_split()` function to separate the dataset into training and testing data.

- **Training Data:** 80%
- **Testing Data:** 20%
- **Random State:** 42

| Dataset | Records |
|---|---:|
| Training Data | 7,995 |
| Testing Data | 1,999 |

## Project Structure

```text
Superstore-Sales-Analysis/
│
├── SLR.ipynb
├── Sample - Superstore.csv
└── README.md
```

## How to Run the Project

**Step 1:** Clone the GitHub repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Install the required libraries.

```bash
pip install pandas scikit-learn jupyter
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `SLR.ipynb`.

**Step 5:** Make sure the dataset CSV file is available in the same project folder.

**Step 6:** Execute all notebook cells one by one.

## Learning Outcomes

Through this project, I gained practical knowledge of:

- Loading datasets using Pandas.
- Exploring structured datasets.
- Performing Exploratory Data Analysis.
- Understanding statistical information.
- Detecting missing values.
- Selecting input and output variables.
- Preparing data for machine learning.
- Splitting datasets into training and testing sets.

## Conclusion

This project helped me understand the basic process of Python-based data analysis. It provided practical experience in exploring datasets, performing statistical analysis, checking data quality, selecting features, and preparing data for machine learning.
