# 📊 Excel Dashboard Process Documentation

---

## 🧹 1. Data Cleaning

Data cleaning is the first and most important step before analysis.

### 🔹 Steps Performed:

* Ensured all column headers are present and unique
* Removed blank rows and columns
* Removed duplicate records
* Standardized data formats (date, number, text)
* Checked for missing values

✔ Clean data ensures accurate analysis and avoids errors in pivot tables ([RowTidy][1])

### 🔹 Importance:

* Improves data quality
* Prevents calculation errors
* Makes dashboard reliable

---

## 📊 2. Pivot Table

A Pivot Table is used to summarize and analyze large datasets.

### 🔹 Steps:

1. Selected dataset
2. Insert → Pivot Table
3. Drag fields into:

   * Rows
   * Columns
   * Values
   * Filters

✔ Pivot tables group data and calculate summaries like sum, count, and average ([Elysiate][2])

### 🔹 Example Used:

* Player-wise Matches Won
* Country-wise Prize Money
* Ranking Analysis

---

## 🧮 3. Advanced Formulas

Advanced formulas are used to perform calculations and data analysis.

### 🔹 Common Formulas Used:

* `IF()` → Logical conditions
* `VLOOKUP()` / `XLOOKUP()` → Data search
* `SUMIFS()` → Conditional sum
* `COUNTIFS()` → Conditional count
* `INDEX + MATCH` → Advanced lookup

### 🔹 Purpose:

* Automate calculations
* Reduce manual work
* Improve accuracy

---

## 📈 4. Data Visualization

Data visualization helps represent data in graphical form.

### 🔹 Tools Used:

* Bar Charts
* Column Charts
* Pie Charts
* Conditional Formatting

✔ Visualization makes it easier to identify trends and patterns

### 🔹 Example:

* Prize Money → Bar Chart
* Matches Won → Column Chart
* Country Distribution → Pie Chart

---

## 🖥️ 5. Interactive Dashboard

An interactive dashboard allows users to explore data dynamically.

### 🔹 Sheet Structure:

#### 📁 Data Sheet

* Contains raw cleaned data
* Used as source for analysis

---

#### 📁 Pivot Sheet

* Contains Pivot Tables
* Used for data summarization

---

#### 📁 Dashboard Sheet

* Contains:

  * Charts
  * Slicers
  * Timeline
* Provides final visualization

---

### 🔹 Features Used:

* **Slicer** → Filter data by category
* **Timeline** → Filter data by date
* **Pivot Charts** → Dynamic charts

✔ Dashboard updates automatically when data changes ([Excel University][3])

---

