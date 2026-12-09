# ApexPlanet Data Analytics Internship – Task 1

## Project Overview
This project was completed as part of my Data Analytics Internship at ApexPlanet Software Pvt. Ltd.

The objective of this task was to understand a given sales dataset, identify data quality issues, perform data cleaning and transformation, and prepare an analysis-ready dataset using Python.

## Dataset Description
The dataset contains sales transaction information, including:

- Order ID
- Order Date
- Customer ID
- Customer Name
- Age
- Gender
- City
- Product
- Category
- Quantity
- Unit Price
- Total Sales

**Original Dataset:** 1,000 rows and 12 columns.

## Tools and Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook / VS Code
- Microsoft Excel

## Tasks Performed

### 1. Data Exploration
- Inspected dataset structure, dimensions and column names.
- Examined data types and statistical summaries.
- Created a data dictionary documenting the dataset variables.

### 2. Data Quality Assessment
- Identified missing values.
- Checked for duplicate records.
- Investigated repeated Order IDs.
- Identified potential outliers using the Interquartile Range (IQR) method.
- Checked data types and formatting.

### 3. Data Cleaning
- Handled missing Age values using median imputation.
- Handled missing City values using mode imputation.
- Converted Order_Date into datetime format.
- Investigated repeated Order IDs without automatically deleting valid transaction records.
- Verified Total_Sales using Quantity and Unit_Price.

### 4. Feature Engineering
Created additional columns from the Order_Date column, including:
- Order Year
- Order Month
- Order Day

## Final Output
The cleaned dataset contains:
- 1,000 records
- 15 columns
- No remaining missing values
- No completely duplicated rows

The cleaned dataset was exported as a CSV file for further analysis.

## Project Structure

```text
ApexPlanet-Data-Analytics/
│
├── cleaned_sales_data.csv
│
├──  Data_Dictionary.xlsx
│
├── Data_Cleaning.ipynb
│
└── README.md
```

## Learning Outcomes
- Understanding real-world datasets.
- Performing data quality assessments.
- Handling missing values and duplicate records.
- Detecting outliers using statistical methods.
- Working with Pandas and NumPy.
- Performing feature engineering.
- Preparing clean datasets for further analysis.

## Conclusion
This project helped me understand the importance of data quality and the process of transforming raw data into a structured, analysis-ready dataset using Python.

**Internship:** ApexPlanet Software Pvt. Ltd.  
**Task:** Task 1 – Data Acquisition, Cleaning and Preparation
