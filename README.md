# Data Job Market Analysis – Exploratory Data Analysis (EDA)

## Project Overview

Understanding the job market is essential for anyone planning a career in data analytics. This project explores the Indian data job market to understand employment trends, identify in-demand technical skills and examine salary patterns across different data-related roles.

Using Python and its data analysis libraries, I performed Exploratory Data Analysis (EDA) on real-world job posting data to investigate Data Analyst, Data Engineer and Data Scientist roles in India.

The project focuses on identifying the most demanded technical skills, analysing changes in skill demand over time, exploring salary distributions and understanding the relationship between skill demand and earning potential.

The primary objective is to identify valuable technical skills and generate data-driven insights that can help aspiring data professionals make informed career and skill-development decisions.

## Business Questions

This project aims to answer the following questions:

1. What are the most in-demand skills for the three most popular data-related job roles in India?
2. How are the in-demand technical skills for Data Analysts trending over time?
3. How well do different data-related job roles and technical skills pay?
4. Which technical skills offer a combination of high demand and higher salaries for Data Analysts?
5. How do different technology categories contribute to the Data Analyst job market?

## Tools & Technologies

The following tools and Python libraries were used throughout this project:

- **Python:** Core programming language used for data analysis and exploration.
- **Pandas:** Data manipulation, cleaning, transformation and aggregation.
- **NumPy:** Numerical operations and calculations.
- **Matplotlib:** Creating charts and visualizing analytical findings.
- **Seaborn:** Creating statistical visualizations and exploring data distributions.
- **Jupyter Notebook:** Performing exploratory analysis and documenting the workflow.
- **Hugging Face Datasets:** Loading the job postings dataset.
- **Git & GitHub:** Version control and project sharing.

## Dataset

**Source:** [Luke Barousse – Data Jobs Dataset (Hugging Face)](https://huggingface.co/datasets/lukebarousse/data_jobs)

The dataset contains real-world job posting information, including job titles, locations, companies, salaries, required technical skills and job posting dates.

### Key Dataset Attributes

| Column | Description |
|---|---|
| `job_title_short` | Standardized job title |
| `job_title` | Original job title from the posting |
| `job_location` | Location of the job |
| `job_country` | Country associated with the job |
| `company_name` | Hiring company |
| `job_posted_date` | Date and time of job posting |
| `job_skills` | Technical skills extracted from job descriptions |
| `salary_year_avg` | Average annual salary where available |
| `salary_hour_avg` | Average hourly salary where available |
| `job_schedule_type` | Employment schedule type |
| `job_work_from_home` | Indicates whether the role supports remote work |

**Analysis Scope:** Job postings from India, with a primary focus on Data Analyst positions.

### Salary Currency Note

Although this project focuses on the Indian job market, I have retained the USD representation used in my original salary analysis rather than converting salary values into INR.

This approach preserves the original numerical values used in the analysis and avoids introducing assumptions through currency conversion. The dataset does not provide a dedicated currency field, so the USD representation should not be interpreted as independently verified currency information or as a confirmed Indian salary benchmark.

Salary analysis is also limited to job postings where salary information is available.

## Data Preparation & Cleaning

Before performing the analysis, the dataset was loaded and prepared using Python and Pandas.

The following steps were performed:

- Imported the required Python libraries.
- Loaded the job postings dataset from Hugging Face into a Pandas DataFrame.
- Inspected the dataset structure, columns, data types and missing values.
- Converted job posting dates into the appropriate datetime format.
- Extracted and converted skill information from string representations into Python lists using `ast.literal_eval()`.
- Filtered job postings to focus on the Indian job market.
- Created separate datasets for Data Analyst, Data Engineer and Data Scientist roles.
- Cleaned and transformed the data as required for individual analyses.

## Analysis & Findings

The project is divided into five Jupyter notebooks, with each notebook addressing a specific aspect of the data job market.

### 1. Exploratory Data Analysis – Introduction

**Objective:** Understand the overall job market and explore the characteristics of data-related job postings in India.

**Analysis performed:**

- Explored the dataset structure, dimensions and data types.
- Examined job titles and identified popular data-related roles.
- Analysed job posting distributions across locations and companies.
- Explored remote-work opportunities and other job-related attributes.
- Investigated Data Analyst job postings across different locations and companies.
- Prepared the dataset for detailed skill and salary analysis.

**Notebook:** `1_EDA.ipynb`

### 2. Skill Demand Analysis

**Objective:** Identify the most frequently requested technical skills for popular data-related job roles.

**Analysis performed:**

- Identified the three most popular data-related job roles.
- Extracted technical skills from job postings using Pandas.
- Expanded nested skill lists using the `explode()` function.
- Counted the frequency of individual skills across job postings.
- Calculated skill demand percentages to understand how frequently employers request specific skills.
- Identified the top five in-demand skills for Data Analysts, Data Engineers and Data Scientists.
- Compared skill requirements across the three roles.

**Visualization:** Bar charts comparing the most demanded technical skills across different data-related roles.

**Notebook:** `2_skillDemand.ipynb`

### 3. Skill Trend Analysis

**Objective:** Understand how the demand for Data Analyst technical skills changes over time.

**Analysis performed:**

- Filtered job postings for Data Analyst roles in India.
- Extracted month information from job posting dates.
- Expanded job skill lists to analyse individual skills.
- Grouped skill demand by month.
- Created pivot tables to organise monthly skill counts.
- Calculated monthly skill demand percentages.
- Identified frequently requested skills and examined their demand patterns over time.

**Visualization:** Line charts showing monthly trends for the top five Data Analyst skills.

**Notebook:** `3_skillsTrends.ipynb`

### 4. Salary Analysis

**Objective:** Explore salary distributions across data-related roles and investigate how compensation varies with technical skills.

**Analysis performed:**

- Filtered Indian job postings with available annual salary information.
- Examined salary distributions across popular data-related job titles.
- Used statistical summaries to understand salary variations.
- Applied box plots to compare salary distributions across different roles.
- Analysed median salaries associated with different technical skills for Data Analyst positions.
- Compared salary values across various technical skills.

**Visualization:**
- Box plots comparing salary distributions across data-related job titles.
- Bar charts comparing the highest-paid technical skills.

**Notebook:** `4_salaryAnalysis.ipynb`

*Note: Salary figures are displayed using the USD representation retained in the analysis. The dataset does not contain a dedicated currency field, so these values should not be treated as verified INR salary benchmarks.*

### 5. Optimal Skills Analysis

**Objective:** Identify technical skills that combine strong job-market demand with higher salary levels.

**Analysis performed:**

- Filtered job postings for Indian Data Analyst positions with available salary information.
- Extracted individual technical skills from job postings.
- Calculated the number of job postings requiring each skill.
- Determined the percentage of job postings requesting each skill.
- Calculated median salary values for individual skills.
- Combined skill demand and salary information to identify potentially valuable skills.
- Grouped technical skills into technology categories such as programming, databases and analyst tools.
- Compared demand and salary levels across different technology categories.

**Visualization:**
- Scatter plots comparing skill demand percentages with median salary values.
- Technology-category visualizations to explore differences between programming, database and analyst tools.

**Notebook:** `5_optimalSkills.ipynb`

## Key Areas of Analysis

The project explores several important aspects of the Indian data job market:

- Most frequently requested technical skills across popular data-related roles.
- Monthly changes in Data Analyst skill demand.
- Salary distributions across different data-related job titles.
- Technical skills associated with higher median salary values.
- The relationship between skill demand and earning potential.
- Differences between programming, database and analyst technologies.

## What I Learned

Through this project, I gained practical experience in:

- Working with real-world datasets using Python.
- Performing Exploratory Data Analysis using Pandas and NumPy.
- Cleaning and transforming datasets for analytical purposes.
- Handling missing values and converting data types.
- Working with nested data using string manipulation and list operations.
- Applying `groupby()`, `value_counts()`, `explode()` and pivot tables.
- Performing statistical analysis using counts, percentages and median values.
- Creating meaningful visualizations using Matplotlib and Seaborn.
- Analysing relationships between job demand, technical skills and salary values.
- Communicating analytical findings through charts and structured analysis.

## Challenges Faced

Some of the key challenges encountered during this project included:

- **Data Cleaning:** Handling missing values, inconsistent entries and different data types during preprocessing.
- **Nested Skill Data:** Extracting and analysing multiple technical skills stored within individual job postings.
- **Trend Analysis:** Organising job postings by month and calculating skill demand percentages accurately.
- **Salary Analysis:** Working with incomplete salary information and retaining the original salary representation without assuming an INR conversion.
- **Data Visualization:** Selecting suitable charts and presenting complex analytical findings in an understandable format.

## Conclusion

This project provided an opportunity to explore the Indian data job market through Python-based Exploratory Data Analysis.

By analysing job demand, technical skill requirements, monthly trends and reported salary patterns, the project demonstrates how data analysis techniques can be used to understand employment trends and identify potentially valuable technical skills.

The combination of Pandas-based data manipulation, statistical analysis and visualizations helped develop a better understanding of real-world data analysis workflows and the importance of data-driven decision-making.

---

**Project Category:** Data Analytics | Exploratory Data Analysis

**Domain:** Indian Job Market

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn

**Author:** VENU R
