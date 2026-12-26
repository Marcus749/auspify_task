# Netflix Dataset – Data Cleaning & Preprocessing

## Project Overview

This project prepares a Netflix titles dataset for further analysis using **Python** and **Pandas**. The workflow checks the raw data, identifies missing and duplicate records, standardizes inconsistent text, transforms date and categorical columns, creates additional analytical features, and exports a cleaned CSV file.

The supplied dataset contains information about Netflix movies and TV shows, including their titles, directors, countries, release years, ratings, durations, and genres.

## Objectives

- Load the Netflix CSV dataset into a Pandas DataFrame.
- Inspect the dataset's structure and data types.
- Identify missing values and duplicate records.
- Handle null values and inconsistent text formats where necessary.
- Convert date and categorical columns into useful data types.
- Create additional columns for analysis.
- Export the cleaned dataset as a new CSV file.

## Tools and Libraries

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Reading, inspecting, cleaning, and transforming tabular data |
| NumPy | Numerical computing support; imported for data-analysis workflows |
| Jupyter Notebook / Google Colab | Running and documenting the code |

Install the required libraries:

```bash
pip install pandas numpy
```

## Dataset Information

**Input file:** `Dataset (1).csv`

The uploaded dataset contains **8,790 rows and 10 columns**.

| Column | Description |
|---|---|
| `show_id` | Unique identifier for a Netflix title |
| `type` | Content type: Movie or TV Show |
| `title` | Title of the content |
| `director` | Director name or names |
| `country` | Country or countries associated with the title |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating |
| `duration` | Movie runtime or number of TV seasons |
| `listed_in` | Genre or category labels |

## Task Workflow

### Step 1: Import the Dataset Using Pandas

The CSV file is loaded into a Pandas DataFrame. The first few records, dataset dimensions, column names, and data types are inspected.

Main functions used:

- `pd.read_csv()` – loads the CSV file.
- `head()` – previews the first five records.
- `shape` – returns the number of rows and columns.
- `info()` – displays column names, non-null counts, and data types.

### Step 2: Identify Missing and Duplicate Records

The dataset is checked for missing values and duplicate records.

Main functions used:

- `isnull().sum()` – counts missing values in each column.
- `duplicated().sum()` – counts completely duplicated rows.
- `drop_duplicates()` – removes duplicate rows, if any are found.

The `show_id` column is also checked for duplicate identifiers. In this supplied dataset, no duplicate identifiers were found.

### Step 3: Handle Null Values and Inconsistent Formats

Text columns are standardized by replacing non-breaking spaces, reducing repeated whitespace, and removing leading or trailing spaces. Empty text values are treated as missing values.

Required identifying fields (`show_id`, `title`, and `type`) are checked before records are used. Missing optional descriptive values in `director`, `country`, `rating`, and `listed_in` are labeled `Unknown` when necessary.

This dataset has no missing values in its original columns, so no original records need to be removed or imputed for missing data. One title containing unwanted trailing whitespace is standardized.

### Step 4: Transform Categorical and Date-Related Columns

- Standardize the `type` values as `Movie` or `TV Show`.
- Normalize the text in the `rating` column.
- Convert `date_added` from text into a Pandas datetime value using the `%m/%d/%Y` format.
- Extract the numeric amount and unit from `duration` (for example, `90 min` becomes `90` and `min`; `2 Seasons` becomes `2` and `season`).
- Convert suitable columns such as `type`, `rating`, and `duration_unit` to Pandas categorical data types.

### Step 5: Create a Clean Dataset for Further Analysis

Four analytical columns are added:

| New column | Description |
|---|---|
| `duration_value` | Numeric duration value |
| `duration_unit` | Duration unit: `min` or `season` |
| `genre_count` | Number of genre labels listed for the title |
| `country_count` | Number of countries listed for the title |

The processed DataFrame is exported to `netflix_cleaned.csv` using `to_csv()`.

## Results

The checks on the supplied input dataset returned the following results:

| Check | Result |
|---|---:|
| Original rows | 8,790 |
| Original columns | 10 |
| Missing values in original dataset | 0 |
| Completely duplicated rows | 0 |
| Duplicate `show_id` values | 0 |
| Invalid `date_added` values after date conversion | 0 |
| Duration values not matching the expected format | 0 |

After adding the four analytical features, the expected cleaned dataset contains **8,790 rows and 14 columns**. Because the supplied dataset already has no null or duplicate records, the cleaning process does not need to delete any rows or fill any original missing values.

## How to Run

1. Put `Dataset (1).csv` and the Python script or notebook in the same project folder.
2. Install the libraries:

   ```bash
   pip install pandas numpy
   ```

3. Run the Python script or execute the notebook cells in order, starting with the imports and dataset-loading step.
4. The script saves the result as `netflix_cleaned.csv` in the working directory.

If you are running the code in Google Colab, upload `Dataset (1).csv` first and update the input path to the uploaded file location if needed.

## Project Structure

```text
netflix-data-cleaning/
├── Dataset (1).csv          # Original dataset
├── README.md                # Project documentation
├── netflix_data_cleaning.py # Python cleaning script (if included)
└── netflix_cleaned.csv      # Generated cleaned dataset
```

## Skills Demonstrated

- Python programming
- Pandas DataFrame operations
- Data inspection and profiling
- Missing-value and duplicate checks
- Text cleaning and standardization
- Date and categorical data transformation
- String extraction and feature engineering
- CSV data export

## Conclusion

The Netflix dataset was inspected, standardized, transformed, and prepared for further analysis. The final output preserves the original records and columns while adding four useful analytical features. The cleaned file can be used for exploratory data analysis, visualization, and other downstream data-analysis tasks.


















# Task 2: Netflix Data Analysis

## Objective
To analyze the Netflix dataset and explore content distribution, top contributing countries, and popular content categories using Python, Pandas, and Matplotlib.

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## Dataset
Netflix Movies and TV Shows Dataset (CSV)

## Task Workflow

**Step 1: Analyze Dataset Structure and Statistics**
- Load the dataset using Pandas.
- Examine the number of rows and columns.
- Analyze dataset information and statistical summaries.

**Step 2: Study Content Distribution by Type**
- Analyze the distribution of Movies and TV Shows.
- Calculate the total number of titles in each category.

**Step 3: Identify Top Countries and Categories**
- Identify the top 10 countries producing Netflix content.
- Find the most common content categories.

**Step 4: Create Visualizations for Key Metrics**
- Create bar charts for content distribution by type.
- Visualize the top 10 countries.
- Visualize the top 10 content categories.

**Step 5: Summarize Findings**
- Calculate the total number of titles.
- Compare Movies and TV Shows.
- Identify the leading country and most common category.
- Present the key findings from the analysis.

## Key Learning Outcomes
- Understanding dataset structure and statistical summaries.
- Analyzing categorical data using Pandas.
- Identifying trends and patterns in Netflix content.
- Creating visualizations using Matplotlib.
- Extracting meaningful insights from real-world datasets.

## Conclusion
This task provides insights into Netflix's content library by analyzing Movies, TV Shows, countries, and categories. It demonstrates how Python can be used for data analysis, visualization, and extracting meaningful information from datasets.
