# Customer Behavior Analysis

## Overview

This project demonstrates an end-to-end **data analytics workflow**, starting from raw data loading and exploration in Python to SQL-based analysis and interactive visualization in Power BI.

The project focuses on understanding the dataset, identifying data quality issues, extracting meaningful insights using SQL, and presenting key findings through a business-friendly dashboard.

## Dataset

The project uses a structured dataset containing transactional/customer/business-related information.

The dataset was:

* Loaded and explored using Python
* Checked for missing values, duplicates, and inconsistencies
* Cleaned and prepared for analysis
* Loaded into MySQL for SQL-based analysis
* Connected to Power BI for visualization

## Tools & Technologies

| Tool                 | Purpose                               |
| -------------------- | ------------------------------------- |
| **Python**           | Data loading, cleaning and EDA        |
| **Pandas**           | Data manipulation and analysis        |
| **Jupyter Notebook** | Exploratory data analysis             |
| **MySQL**            | Data storage and SQL analysis         |
| **SQL**              | Data extraction and business analysis |
| **Power BI**         | Dashboard and data visualization      |

## Project Workflow

### 1. Data Loading

The dataset was imported into Python using Pandas and its structure was examined to understand:

* Number of rows and columns
* Data types
* Missing values
* Duplicate records
* Basic statistical information

### 2. Exploratory Data Analysis

EDA was performed to identify patterns, trends, and potential data quality issues.

Key activities included:

* Descriptive statistics
* Distribution analysis
* Category-level analysis
* Missing-value analysis
* Outlier identification
* Relationship analysis between important variables

### 3. Data Cleaning

The dataset was cleaned before performing further analysis.

Major steps included:

* Handling missing values
* Removing duplicate records
* Correcting data types
* Standardizing inconsistent values
* Handling outliers where appropriate
* Preparing the final dataset for SQL analysis

### 4. SQL Analysis

The cleaned dataset was loaded into **MySQL** for structured analysis.

SQL queries were used to answer business-oriented questions such as:

* Which categories/products/customers perform best?
* What are the key trends over time?
* Which segments contribute the most to overall performance?
* Are there significant differences between categories?
* What are the important performance indicators?

SQL concepts used include:

* `SELECT`, `WHERE`, `GROUP BY`
* Aggregate functions
* `JOIN`
* `CASE WHEN`
* Subqueries
* CTEs
* Window functions
* Date-based analysis

### 5. Power BI Dashboard

The analyzed data was used to create an interactive Power BI dashboard.

The dashboard provides:

* KPI cards for key metrics
* Trend analysis
* Category/segment comparisons
* Interactive filters and slicers
* Charts highlighting important patterns
* Business-focused insights

## Dashboard

The Power BI dashboard converts the analytical findings into an easy-to-understand visual format.

**Key dashboard areas:**

* Overall performance
* Trends over time
* Category/segment performance
* Top and bottom performers
* Key business KPIs

> Add a screenshot of the Power BI dashboard here.

## Results & Insights

The analysis helped identify important trends, performance differences, and patterns within the dataset.

Key findings include:

* Identified the major contributors to overall performance
* Highlighted high- and low-performing categories/segments
* Identified important trends over time
* Uncovered data quality issues during the cleaning process
* Converted raw data into actionable business insights

The project demonstrates how raw data can be transformed into **clean, structured, and decision-ready information** using Python, SQL, and Power BI.

## How to Run

### Prerequisites

Make sure the following are installed:

* Python 3.x
* Jupyter Notebook
* MySQL
* Power BI Desktop

### Steps

1. Clone or download this repository.

2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy pymysql
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Run the notebook to:

   * Load the dataset
   * Perform EDA
   * Clean the data
   * Prepare the final dataset

5. Load the cleaned dataset into MySQL.

6. Run the SQL scripts provided in the `SQL` folder.

7. Open the Power BI `.pbix` file.

8. Update the MySQL connection details if required and refresh the dashboard.

## Project Structure

```text
Data-Analytics-Project/
│
├── data/
│   └── dataset.csv
│
├── notebooks/
│   └── data_analysis.ipynb
│
├── sql/
│   └── analysis_queries.sql
│
├── powerbi/
│   └── dashboard.pbix
│
├── README.md
└── requirements.txt
```

## Skills Demonstrated

* Python & Pandas
* Exploratory Data Analysis
* Data Cleaning
* SQL & MySQL
* Business-oriented Data Analysis
* Data Visualization
* Power BI Dashboard Development
* Translating raw data into actionable insights
