# Data Analytics Project

## Overview

This project demonstrates an end-to-end **data analytics workflow** using Python, SQL, and Power BI. The objective is to extract insights from a dataset by performing data cleaning, exploratory analysis, database querying, and building an interactive dashboard for visualization. The final insights are summarized in a report and presentation.

This project highlights practical data analytics skills commonly used in industry, including **data processing, SQL querying, dashboard development, and business insight generation**.

---

## Dataset

The dataset used in this project contains structured data suitable for analysis and visualization.

**Dataset characteristics:**

* Multiple variables describing different aspects of the data
* Includes both **categorical and numerical features**
* Suitable for performing **EDA, data cleaning, and SQL-based analysis**

The dataset is loaded into Python for preprocessing and later stored in a relational database for SQL analysis.

---

## Tools & Technologies

The following tools were used throughout the project:

* **Python** – Data loading, cleaning, and exploratory data analysis
* **Pandas & NumPy** – Data manipulation and preprocessing
* **Matplotlib / Seaborn** – Data visualization during EDA
* **SQL (PostgreSQL / MySQL / SQL Server)** – Data querying and analysis
* **Power BI** – Interactive dashboard creation
* **Gamma** – Presentation (PPT) generation
* **Jupyter Notebook** – Development and analysis environment

---

## Project Workflow

### 1. Data Loading

* Import the dataset using Python.
* Load the data into a Pandas DataFrame.
* Inspect the structure of the dataset using basic functions such as:

  * `head()`
  * `info()`
  * `describe()`

---

### 2. Exploratory Data Analysis (EDA)

EDA was performed to understand patterns and relationships in the data.

Key steps included:

* Checking dataset dimensions and column types
* Identifying missing values
* Understanding distributions of variables
* Creating visualizations to identify trends and correlations

Common plots used:

* Histograms
* Bar charts
* Correlation heatmaps
* Boxplots

---

### 3. Data Cleaning

Data preprocessing ensured the dataset was suitable for analysis.

Cleaning steps included:

* Handling missing values
* Removing duplicates
* Standardizing column formats
* Converting data types where necessary
* Handling inconsistent values

---

### 4. SQL Analysis

The cleaned dataset was loaded into a **relational database**.

SQL queries were used to:

* Aggregate data
* Filter relevant records
* Calculate metrics
* Segment users/customers
* Generate analytical summaries

Examples of SQL operations:

* `GROUP BY`
* `JOIN`
* `CASE WHEN`
* Window functions
* Aggregations (`SUM`, `AVG`, `COUNT`)

---

### 5. Power BI Dashboard

An interactive dashboard was built in **Power BI** to visualize key insights.

Dashboard features include:

* KPI cards
* Interactive filters (slicers)
* Trend charts
* Category comparisons
* Summary metrics

The dashboard allows users to explore insights dynamically.

---

## Results & Insights

The analysis produced several meaningful insights from the dataset, such as:

* Key trends and patterns within the data
* Identification of important segments or categories
* Metrics useful for decision-making
* Visual summaries of the data through dashboards

These insights are presented through:

* The Power BI dashboard
* A written analysis report
* A presentation summarizing the findings

---

## Presentation

A presentation was created using **Gamma** to communicate the results clearly.

The presentation includes:

* Problem statement
* Data overview
* Analysis process
* Key insights
* Dashboard highlights
* Final conclusions

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/data-analytics-project.git
cd data-analytics-project
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2
```

### 3. Run the Analysis

Open the Jupyter Notebook and run the analysis step by step.

```bash
jupyter notebook
```

### 4. Run SQL Queries

Load the dataset into your SQL database and execute the provided SQL scripts to reproduce the analysis.

### 5. Open the Dashboard

Open the **Power BI (.pbix)** file to explore the interactive dashboard.

---

## Project Structure

```
data-analytics-project
│
├── data
│   └── dataset.csv
│
├── notebooks
│   └── analysis.ipynb
│
├── sql
│   └── queries.sql
│
├── dashboard
│   └── dashboard.pbix
│
├── report
│   └── analysis_report.pdf
│
├── presentation
│   └── project_presentation.pptx
│
└── README.md
```

---

## Conclusion

This project demonstrates the complete **data analytics pipeline**, from raw data to actionable insights. It showcases practical experience with **Python, SQL, and Power BI**, along with the ability to communicate findings effectively through reports and presentations.
