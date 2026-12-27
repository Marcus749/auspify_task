# Netflix Dataset – Data Cleaning, Preprocessing & Analysis

## Project Overview

This project focuses on cleaning, preprocessing, and analyzing a Netflix Movies and TV Shows dataset using **Python, Pandas, NumPy, and Matplotlib**.

The project is divided into two tasks:

- **Task 1: Data Cleaning & Preprocessing** – Inspecting raw data, identifying missing and duplicate records, standardizing inconsistent formats, transforming columns, and creating analytical features.
- **Task 2: Exploratory Data Analysis (EDA)** – Analyzing dataset statistics, studying content distribution, identifying top countries and categories, creating visualizations, and summarizing meaningful insights.

The objective is to transform raw Netflix data into a clean and structured dataset and perform exploratory analysis to understand Netflix's content library.

---

## Project Objectives

- Load and inspect the Netflix CSV dataset.
- Understand dataset structure, dimensions, and data types.
- Identify missing values and duplicate records.
- Handle null values and inconsistent text formats.
- Transform categorical and date-related columns.
- Create additional analytical features.
- Analyze Movies and TV Shows distribution.
- Identify top countries and content categories.
- Create visualizations for important metrics.
- Summarize findings and extract meaningful insights.
- Export the cleaned dataset for further analysis.

## Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data cleaning, manipulation, and analysis |
| NumPy | Numerical computing support |
| Matplotlib | Data visualization |
| Jupyter Notebook / Google Colab | Running and documenting code |

### Installation

```bash
pip install pandas numpy matplotlib
```

---

# Task 1: Netflix Data Cleaning & Preprocessing

## Objective

To clean and preprocess the Netflix dataset by identifying missing and duplicate records, handling inconsistent formats, transforming columns, and preparing a structured dataset for further analysis.

## Dataset Information

**Input File:** `Dataset (1).csv`

The supplied dataset contains **8,790 rows and 10 columns**.

| Column | Description |
|---|---|
| `show_id` | Unique identifier for a Netflix title |
| `type` | Movie or TV Show |
| `title` | Title of the content |
| `director` | Director name or names |
| `country` | Country associated with the title |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating |
| `duration` | Movie runtime or number of TV seasons |
| `listed_in` | Genre or category labels |

## Task Workflow

### Step 1: Import the Dataset Using Pandas

- Load the CSV file using Pandas.
- Preview the first five records.
- Examine the dataset dimensions.
- Inspect column names and data types.

**Main functions:** `pd.read_csv()`, `head()`, `shape`, `info()`.

### Step 2: Identify Missing and Duplicate Records

- Check missing values in each column.
- Identify completely duplicated records.
- Check duplicate identifiers in `show_id`.
- Remove duplicate rows if found.

**Main functions:** `isnull().sum()`, `duplicated().sum()`, `drop_duplicates()`.

### Step 3: Handle Null Values and Inconsistent Formats

- Standardize text values.
- Remove unwanted spaces.
- Replace non-breaking spaces.
- Handle missing optional descriptive values where necessary.
- Check required identifying fields.

The supplied dataset contains no missing values in its original columns and no duplicate records.

### Step 4: Transform Categorical and Date-Related Columns

- Standardize `type` values.
- Normalize the `rating` column.
- Convert `date_added` into Pandas datetime format.
- Extract numerical values and units from `duration`.
- Convert suitable columns into categorical data types.

### Step 5: Create a Clean Dataset for Further Analysis

Four additional analytical columns are created:

| New Column | Description |
|---|---|
| `duration_value` | Numeric duration value |
| `duration_unit` | Duration unit (min or season) |
| `genre_count` | Number of genre labels |
| `country_count` | Number of countries listed |

Export the processed dataset using `to_csv()`.

**Output File:** `netflix_cleaned.csv`

## Task 1: Results

| Check | Result |
|---|---:|
| Original Rows | 8,790 |
| Original Columns | 10 |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Duplicate `show_id` Values | 0 |
| Invalid Dates | 0 |
| Invalid Duration Formats | 0 |
| Final Rows | 8,790 |
| Final Columns | 14 |

The original records are preserved while four additional analytical features are created.

---

# Task 2: Netflix Data Analysis

## Objective

To analyze the Netflix dataset and explore content distribution, top contributing countries, and popular content categories using Python, Pandas, and Matplotlib.

## Task Workflow

### Step 1: Analyze Dataset Structure and Statistics

- Load the dataset using Pandas.
- Examine the number of rows and columns.
- Analyze dataset information and statistical summaries.

**Main functions:** `shape`, `info()`, `describe()`.

### Step 2: Study Content Distribution by Type

- Analyze the distribution of Movies and TV Shows.
- Calculate the total number of titles in each category.
- Compare Movies and TV Shows.

**Main function:** `value_counts()`.

### Step 3: Identify Top Countries and Categories

- Identify the top 10 countries producing Netflix content.
- Find the most common content categories.
- Analyze country and genre distribution.

**Main functions:** `str.split()`, `explode()`, `value_counts()`.

### Step 4: Create Visualizations for Key Metrics

Create visualizations using Matplotlib to understand:

- Content distribution by type.
- Top 10 countries.
- Top 10 content categories.

**Main library:** `Matplotlib`.

### Step 5: Summarize Findings

- Calculate the total number of titles.
- Compare Movies and TV Shows.
- Identify the leading country.
- Identify the most common category.
- Present key findings from the analysis.

## Task 2: Key Analysis Metrics

| Metric | Description |
|---|---|
| Total Titles | Total number of Netflix titles |
| Movies | Total number of Movies |
| TV Shows | Total number of TV Shows |
| Top Countries | Countries with the highest content counts |
| Top Categories | Most common Netflix content categories |
| Content Distribution | Comparison of Movies and TV Shows |

## Visualizations

The project includes three main visualizations:

1. **Content by Type:** Comparison of Movies and TV Shows.
2. **Top 10 Countries:** Countries with the highest number of titles.
3. **Top 10 Categories:** Most frequently listed content categories.

## Task 2: Key Learning Outcomes

- Understanding dataset structure and statistical summaries.
- Analyzing categorical data using Pandas.
- Identifying trends and patterns in Netflix content.
- Creating visualizations using Matplotlib.
- Extracting meaningful insights from real-world datasets.

---

# How to Run the Project

1. Download or place the Netflix CSV dataset in your project folder.
2. Install the required Python libraries.

```bash
pip install pandas numpy matplotlib
```

3. Open the Python script or Jupyter Notebook.
4. Update the dataset file path if necessary.
5. Run Task 1 to clean and preprocess the raw dataset.
6. Generate `netflix_cleaned.csv`.
7. Run Task 2 using the cleaned dataset.
8. Review the statistical results, visualizations, and final findings.

---

## Project Structure

```text
Netflix-Data-Analysis/
│
├── Dataset (1).csv
│
├── Task-1-Data-Cleaning/
│   ├── netflix_data_cleaning.ipynb
│   └── netflix_cleaned.csv
│
├── Task-2-Data-Analysis/
│   └── netflix_analysis.ipynb
│
└── README.md
```

---

## Skills Demonstrated

- Python Programming
- Pandas DataFrame Operations
- NumPy Fundamentals
- Data Inspection and Profiling
- Missing Value and Duplicate Detection
- Data Cleaning and Standardization
- Date and Categorical Data Transformation
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- Data Interpretation and Reporting

---

## Conclusion

This project demonstrates the complete data analytics workflow using a Netflix Movies and TV Shows dataset.

In **Task 1**, the raw dataset is inspected, cleaned, standardized, and transformed into a structured dataset with four additional analytical features.

In **Task 2**, exploratory data analysis is performed to understand content distribution, identify top countries and categories, and visualize important metrics.

Together, these tasks demonstrate how Python libraries such as Pandas, NumPy, and Matplotlib can be used to transform raw data into meaningful insights and prepare datasets for further analysis.

**Project Outcome:** A cleaned Netflix dataset and an exploratory analysis of Netflix's content library.
