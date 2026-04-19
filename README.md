# Overview
This project consists of an R script (Quarto Markdown) and a Python Jupyter Notebook designed to automate and standardise the analysis and visualisation of Windows System Eventlogs. The toolkit features comprehensive data pre-processing, flexible filtering mechanisms, and high-quality tabular and graphical reporting.

Key features of this analysis pipeline include:
* **Written in Two Languages**: The analysis scripts are provided in both R (`.qmd`) and Python (`.ipynb`), executing the exact same logic in two different languages.
* **Dynamic Filtering**: Enforces flexible data filtering options based on Eventlog levels, week numbers, specific months, or custom date ranges to accurately target desired timeframes and events.
* **Data Pre-processing**: Automatically handles missing values, casts data types (e.g., converting strings to datetime and categorical variables), and generates derived temporal features (Year, Month, Day, Day of Week, Week Number) for granular analysis.
* **Comprehensive Visualisation**: Produces detailed summaries and visualisations, including overall event counts, rates by level, and chronological breakdowns (by Year/Month, Day of Week, and Hour).
* **Easy-to-Read Reporting**: Utilises `gt` in R and `great_tables` in Python to generate polished, publication-ready summary tables.

# File Structure and Components
To ensure maintainability and reusability, the project is divided into distinct files for each language environment:

* **`EventlogVisualisation.qmd` (R Analysis Script):**
  A Quarto Markdown document orchestrating the eventlog analysis workflow in R. It utilises `tidyverse` for robust data manipulation, `scales` for formatting, and `gt` for rendering summary tables.

* **`EventlogVisualisation.ipynb` (Python Analysis Notebook):**
  A Jupyter Notebook executing the exact same analytical pipeline in Python. It leverages `polars` for high-performance data manipulation, `pandas`, `matplotlib`, and `seaborn` for visualisation, and `great_tables` for table generation.

* **`WindowsSystemEventlog.csv` (Sample Input Data):**
  The expected input file containing the raw Windows Eventlog data. It must include columns such as `Level`, `Date and Time`, `Source`, `Event ID`, and `Task Category`.

# Input and Configuration
The scripts are designed with configurable variables at the beginning of the code, allowing for dynamic execution without altering the core logic. The expected configuration arguments are:
* **`dataFile`**: The file path to the input CSV data (defaulting to `"WindowsSystemEventlog.csv"`).
* **`exclude_filter_level` & `include_filter_level`**: Lists of strings (e.g., `["Information"]` or `["Error"]`) to filter the event logs based on severity levels.
* **`include_weekNo`**: A list or vector defining the acceptable range of week numbers to process.
* **`first_x_month` & `last_x_month`**: Integers specifying relative month-based filtering to process the most recent or relevant logs.
* **`from_date` & `to_date`**: Strings defining precise datetime boundaries (e.g., `"2026-03-01 00:00:00"`) for targeted analysis.