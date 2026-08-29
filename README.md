# Pola Jeevana – Data Analyst Internship Portfolio

## ApexPlanet Software Pvt. Ltd. – Data Analytics Internship

This repository is the master portfolio for my **ApexPlanet Data Analytics Internship**.

The portfolio brings together the work completed across all four internship tasks, covering the complete progression from data preparation and exploratory analysis to interactive dashboarding, statistical validation, and data storytelling.

---

## Internship Overview

During the internship, I worked through a structured data analytics workflow:

**Data Preparation → Exploratory Data Analysis → Deep-Dive Analysis → Interactive Dashboarding → Statistical Validation → Data Storytelling**

The project uses sales transaction data containing customer, product, category, quantity, pricing, and sales information.

---

# Completed Tasks

## Task 1 – Data Immersion & Wrangling

### Objective

The first task focused on understanding the dataset, identifying data-quality issues, cleaning the data, performing transformations, and preparing an analysis-ready dataset.

### Work Completed

* Explored the dataset using Python and Pandas.
* Checked dataset dimensions, column names, data types, missing values, and duplicate records.
* Identified missing values in the `Age` and `City` columns.
* Handled missing Age values using the median.
* Handled missing City values using the mode.
* Converted `Order_Date` from text to datetime format.
* Verified that no duplicate records were present.
* Created `Order_Month`, `Order_Year`, and `Order_Quarter`.
* Created a data dictionary documenting the dataset variables.

### Tools Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Microsoft Excel

### Task Files

The complete Task 1 work is available in the existing project repository:

[View Task 1 – Data Immersion & Wrangling](https://github.com/polajeevana10062005/ApexPlanet-DataAnalytics-Internship/tree/main/Task%201%20Data%20Immersion%20%26%20Wrangling)

---

## Task 2 – Exploratory Data Analysis & Business Intelligence

### Objective

Task 2 focused on identifying patterns, trends, and relationships in the cleaned sales data through exploratory analysis and SQL-based business questions.

### Work Completed

* Performed descriptive statistics.
* Analysed sales by gender.
* Analysed sales by category.
* Analysed sales by city.
* Analysed sales by product.
* Created histograms for numerical variables.
* Created a scatter plot for Age and Total Sales.
* Created a correlation matrix.
* Created a correlation heatmap.
* Developed SQL queries to answer business questions.
* Created a static sales dashboard in Microsoft Excel.

### Business Questions

The SQL analysis covered questions including:

* Total records
* Total orders
* Total revenue
* Orders by category
* Highest revenue city
* Average order value
* Top 5 products by revenue
* Average age by gender
* Highest average sales by city
* Total quantity sold

### Tools Used

* Microsoft Excel
* SQL Server Management Studio (SSMS)
* SQL
* Pivot Tables
* Pivot Charts
* Data Analysis ToolPak
* Conditional Formatting

### Task Files

[View Task 2 – Exploratory Data Analysis & Business Intelligence](https://github.com/polajeevana10062005/ApexPlanet-DataAnalytics-Internship/tree/main/Task%202%20Exploratory%20Data%20Analysis%20%28EDA%29%20%26%20Business%20Intelligence)

---

## Task 3 – Deep-Dive Analysis & Interactive Dashboarding

### Objective

Task 3 focused on deeper business analysis and the development of an interactive Power BI dashboard.

**Customer Segmentation** was selected as the deep-dive analysis area.

### Core KPIs

| KPI                      |    Value |
| ------------------------ | -------: |
| Total Revenue            | ₹139.40M |
| Total Customers          |      947 |
| Average Customer Revenue | ₹147.20K |
| Repeat Customer Rate     |    5.49% |

### Customer Segmentation

Customers were divided into four revenue-based segments:

* High Value
* Medium-High Value
* Medium-Low Value
* Low Value

### Segment Revenue

| Customer Segment  | Revenue |
| ----------------- | ------: |
| High Value        |    ₹77M |
| Medium-High Value |    ₹38M |
| Medium-Low Value  |    ₹19M |
| Low Value         |     ₹6M |

The High Value segment generated the largest share of revenue.

### Interactive Dashboard

The Power BI dashboard includes:

* KPI cards
* Customer segmentation analysis
* Revenue by customer segment
* Average customer revenue by segment
* City slicer
* Gender slicer
* Category slicer
* Order Year slicer

The slicers were tested to provide interactive filtering of the dashboard.

### Tools Used

* Microsoft Power BI Desktop
* DAX
* Power BI Data Model
* Power BI Visualizations
* Power BI Slicers

### Live Dashboard

[Open the Power BI Dashboard](https://app.powerbi.com/links/3eJoSiDDKX?ctid=fafd78b6-4b03-4aa3-93f6-bd0a0b237df5&pbi_source=linkShare&bookmarkGuid=6d383ae2-632e-469e-81c4-d29819a7f8abs)

### Task Files

[View Task 3 – Deep-Dive Analysis & Interactive Dashboarding](https://github.com/polajeevana10062005/ApexPlanet-DataAnalytics-Internship/tree/main/Task%203%20Deep-Dive%20Analysis%20%26%20Interactive%20Dashboarding)

---

## Task 4 – Data Storytelling & Statistical Validation

### Objective

Task 4 brought together the findings from Tasks 1–3 into a business-oriented data story and applied statistical hypothesis testing to validate a key finding.

### Business Question

**Is there a statistically significant difference in average Total Sales between male and female customers?**

### Hypotheses

**Null Hypothesis (H₀):**
There is no statistically significant difference in average Total Sales between male and female customers.

**Alternative Hypothesis (H₁):**
There is a statistically significant difference in average Total Sales between male and female customers.

### Statistical Test

**Independent Two-Sample t-Test (Welch's t-test)**

Significance level:

**α = 0.05**

### Results

| Measure             |      Female |        Male |
| ------------------- | ----------: | ----------: |
| Records             |         489 |         511 |
| Average Total Sales | ₹136,883.21 | ₹141,807.34 |

Difference in average Total Sales:

**₹4,924.13**

Test results:

* **t-statistic:** 0.683
* **p-value:** 0.495
* **95% Confidence Interval:** −₹9,231.58 to ₹19,079.85

### Statistical Conclusion

Since the p-value of **0.495** is greater than the significance level of **0.05**, the null hypothesis was not rejected.

Therefore, the analysis did not provide statistically significant evidence of a difference in average Total Sales between male and female customers.

### Business Conclusion

The analysis indicates that gender should not be assumed to be a significant driver of average Total Sales based on this dataset alone.

### Task Files

[View Task 4 – Data Storytelling & Statistical Validation](https://github.com/polajeevana10062005/ApexPlanet-DataAnalytics-Internship/tree/main/Task%204%20Data%20Storytelling%20%26%20Statistical%20Validation)

---

# Key Learnings

Through the four internship tasks, I developed practical experience in:

* Data exploration
* Data cleaning
* Missing-value handling
* Data transformation
* Feature engineering
* Data dictionaries
* Exploratory Data Analysis
* Descriptive statistics
* SQL business analysis
* Pivot Tables and Pivot Charts
* Correlation analysis
* Heatmap visualization
* Dashboard development
* KPI definition
* Customer segmentation
* Power BI
* DAX
* Interactive data visualization
* Hypothesis formulation
* Statistical hypothesis testing
* Business interpretation
* Data storytelling
* Business recommendations
* GitHub project organization

---

# Technical Skills Demonstrated

### Programming & Data Analysis

* Python
* Pandas
* NumPy
* Jupyter Notebook

### Database & Querying

* SQL
* SQL Server Management Studio (SSMS)

### Data Visualization & Business Intelligence

* Microsoft Excel
* Microsoft Power BI
* Pivot Tables
* Pivot Charts
* Power BI Slicers
* KPI dashboards
* Correlation visualizations

### Statistical Analysis

* Descriptive statistics
* Correlation analysis
* Independent two-sample t-test
* Welch's t-test
* p-value interpretation
* Confidence intervals
* Hypothesis testing

### Documentation & Portfolio

* Microsoft Word
* PowerPoint
* GitHub
* Technical documentation
* Business-oriented data storytelling

---

# End-to-End Project Journey

| Task   | Focus                                      | Main Outcome                                        |
| ------ | ------------------------------------------ | --------------------------------------------------- |
| Task 1 | Data Immersion & Wrangling                 | Clean and analysis-ready dataset                    |
| Task 2 | EDA & Business Intelligence                | Business analysis, SQL queries and static dashboard |
| Task 3 | Deep-Dive & Interactive Dashboarding       | Customer segmentation and Power BI dashboard        |
| Task 4 | Data Storytelling & Statistical Validation | Business presentation and hypothesis testing        |

---

# Final Presentation

The final presentation brings together the major findings from the internship, including:

* Data preparation findings
* EDA findings
* Customer segmentation insights
* Power BI dashboard findings
* Statistical hypothesis testing
* Business conclusions
* Recommendations and call to action

The refined final presentation is included in this master portfolio repository.

---

# Internship Outcome

This internship provided an end-to-end practical experience in data analytics, progressing from raw data preparation to business analysis, interactive dashboarding, statistical validation, and final data storytelling.

The completed work demonstrates the ability to transform business data into structured analysis, visual insights, and evidence-based business conclusions.

---

## ApexPlanet Software Pvt. Ltd.

**Data Analytics Internship**

**Portfolio:** Pola Jeevana

**Master Repository:**
https://github.com/polajeevana10062005/PolaJeevana-DataAnalyst-Internship-Portfolio
