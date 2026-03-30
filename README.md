# Property & Utility Meter Data Analysis 🏢⚡

This project is a comprehensive data analysis assignment focused on evaluating utility consumption across various properties. By integrating multiple datasets—ranging from property details to specific meter readings—this project demonstrates how to merge, clean, and analyze relational data using Python to extract meaningful insights about building energy or utility usage.

## 👤 Author
* **Name:** German Eduardo Meins Aguila
* **Student ID:** NF1028738
*(Note: This was developed as part of a Python Group Assignment).*

---

## 📂 Project Structure

The repository contains the main analysis notebook and four relational datasets:

* **`Python group Assignment.ipynb`**: The core Jupyter Notebook containing all the Python code, data wrangling, merges, and visualizations.
* **`properties.csv`**: Metadata about the buildings/properties being analyzed (e.g., size, location, building ID).
* **`meters.csv`**: Details about the specific utility meters installed at the properties (e.g., meter ID, utility type).
* **`meter_entries.csv`**: The actual time-series or sequential reading data from the meters (consumption logs, dates, values).
* **`uses.csv`**: Information detailing the specific use-cases or categorizations of the properties (e.g., office, residential, commercial).

---

## 🚀 Key Objectives & Analysis

### 1. Data Integration (Merging & Joining)
* Combining relational data from four distinct CSV files using common keys (like Property ID or Meter ID).
* Creating a unified, comprehensive dataset ready for exploratory data analysis (EDA).

### 2. Exploratory Data Analysis (EDA)
* **Data Cleaning:** Handling missing values, standardizing date formats in meter entries, and ensuring correct data types for consumption values.
* **Consumption Tracking:** Analyzing utility usage trends across different property types and use cases.
* **Outlier Detection:** Identifying anomalous meter readings or properties with unusually high consumption.

### 3. Data Visualization
Generating clear and informative charts (using libraries like Matplotlib and Seaborn) to visualize:
* Total consumption per property type.
* Time