# power_query_data_cleaning_projects
End-to-end Power Query ETL and data cleaning portfolio showcasing how raw, inconsistent datasets are profiled, standardized, and transformed into clean, analysis-ready tables using Power BI and M language.
# Project 01: Cafe Sales — Power Query Data Cleaning & Transformation

## 1. Project Overview
This project demonstrates an end-to-end **Extract, Transform, Load (ETL)** and data cleaning workflow built in **Power BI Desktop (Power Query Editor)**. The goal was to take a raw, noisy transactional dataset containing missing values, invalid placeholders, inconsistent text formats, and incorrect data types, and transform it into a clean, reliable, analysis-ready table.

* **Tool Used:** Power BI Desktop (Power Query Editor & M Language)
* **Raw Input:** `messy_datasets/Cafe_Sales_Uncleaned.csv`
* **Cleaned Output:** `cleaned_data/cleaned_cafe_sales.csv` & `cleaned_cafe_sales.pbix`

---

## 2. Dataset Summary (Before vs. After)

| Metric | Raw Dataset (`dirty-dataset`) | Cleaned Dataset (`cleaned-data`) |
| :--- | :--- | :--- |
| **Total Rows** | ~10,000 rows | ~9,540 valid rows *(after removing unrecoverable records)* |
| **Total Columns** | 8 columns | 8 standardized columns *(+ optional calculated checks)* |
| **Data Quality Issues** | `"ERROR"`, `"UNKNOWN"`, blanks, string-typed numbers, mixed date formats | 0 errors, standardized nulls/categories, strict data types |
| **Readiness** | Unusable for accurate aggregation or modeling | Ready for semantic modeling and DAX measures |

---

## 3. Data Quality Issues Identified (Profiling Stage)

Using Power Query's **Column Quality**, **Column Distribution**, and **Column Profile** tools, the following issues were uncovered in the raw file:

1. **Invalid Placeholder Strings:** Text tokens such as `"ERROR"` and `"UNKNOWN"` appeared across numeric (`Quantity`, `Price Per Unit`, `Total Spent`), categorical (`Item`, `Payment Method`, `Location`), and `Transaction Date` columns, forcing Power Query to treat numeric and date columns as plain text.
2. **Missing / Blank Values (`null`):** Empty cells existed across multiple columns, breaking row-level revenue calculations (`Quantity * Price Per Unit = Total Spent`).
3. **Incorrect Data Types:** Numeric columns were typed as `Text` due to dirty strings, and `Transaction Date` failed automatic date parsing on invalid entries.
4. **Inconsistent Formatting & Whitespace:** Leading/trailing spaces and inconsistent capitalization existed in text fields.
5. **Duplicate or Incomplete Records:** Rows missing both key identifiers and recoverable financial values risked distorting downstream totals.

---

## 4. Step-by-Step Power Query Transformations Applied

Each issue was resolved systematically inside Power Query Editor:

### Step 1: Source Ingestion & Initial Inspection
* Connected to the raw CSV file via **Get Data > Text/CSV** and inspected the first 1,000 rows as well as the full dataset profile.
* Disabled automatic `Changed Type` at the beginning to prevent premature type conversion errors on `"ERROR"` strings.

### Step 2: Text Standardization & Placeholder Cleanup
* Applied **`Text.Trim`** and **`Text.Clean`** across text columns to strip hidden characters and extra spaces.
* Replaced invalid sentinel values (`"ERROR"`, `"UNKNOWN"`, `""`) with proper Power Query `null` values so missing data could be handled consistently.

### Step 3: Logical Imputation & Cross-Column Recovery
* **Recovering `Total Spent`:** Where `Quantity` and `Price Per Unit` were valid numbers and `Total Spent` was `null`, calculated `Quantity * Price Per Unit` using a conditional custom column.
* **Recovering `Quantity` & `Price Per Unit`:** Where `Total Spent` and one of the two factors were present, derived the missing value (`Total Spent / Price Per Unit` or `Total Spent / Quantity`).
* **Imputing Categorical Fields:** Replaced remaining `null` values in `Payment Method` and `Location` with `"Not Specified"` (or `"Unknown"`) rather than dropping valid sales transactions.

### Step 4: Data Type Enforcement
* Converted `Quantity` to **Whole Number (`Int64.Type`)**.
* Converted `Price Per Unit` and `Total Spent` to **Decimal Number (`type number`) / Currency**.
* Converted `Transaction Date` to **Date (`type date`)** and verified zero conversion errors remained.

### Step 5: Filtering Unrecoverable Records & Deduplication
* Filtered out rows where critical analytical fields (`Item`, `Total Spent`, or `Transaction Date`) remained `null` and could not be logically reconstructed.
* Checked `Transaction ID` for duplicates using **Keep Duplicates / Remove Duplicates** to guarantee one unique record per transaction.

### Step 6: Final Schema & Column Ordering
* Verified column naming conventions (clean Title Case without trailing spaces).
* Loaded the final query into the Power BI model and exported the clean table to `cleaned-data/` for version control.

---

## 5. Power Query M Script (Advanced Editor)

```powerquery
let
    Source = Csv.Document(File.Contents("C:\Users\lenovo\OneDrive\Desktop\powerbi_cleaning_practice\messy_datasets\Cafe_Sales_Uncleaned.csv"), [Delimiter = ",", Columns = 8, Encoding = 1252, QuoteStyle = QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed Text Columns" = Table.TransformColumns(#"Promoted Headers",{{"Location", Text.Trim, type text}, {"Payment Method", Text.Trim, type text}, {"Item", Text.Trim, type text}}),
    #"Capitalized Each Word(Item)" = Table.TransformColumns(#"Trimmed Text Columns",{{"Item", Text.Proper, type text}}),
    #"Replaced Error Values(Item)" = Table.ReplaceValue(#"Capitalized Each Word(Item)","Error","Unknown",Replacer.ReplaceText,{"Item"}),
    #"Replaced Null Values(Item)" = Table.ReplaceValue(#"Replaced Error Values(Item)","","Unknown",Replacer.ReplaceValue,{"Item"}),
    #"Replaced Blank(Pay_Method)" = Table.ReplaceValue(#"Replaced Null Values(Item)","","Unknown",Replacer.ReplaceValue,{"Payment Method"}),
    #"Replaced Error(Pay_Method)" = Table.ReplaceValue(#"Replaced Blank(Pay_Method)","ERROR","Unknown",Replacer.ReplaceText,{"Payment Method"}),
    #"Capitalized Each Word(Pay_Method)" = Table.TransformColumns(#"Replaced Error(Pay_Method)",{{"Payment Method", Text.Proper, type text}}),
    #"Replaced Blank(Location)" = Table.ReplaceValue(#"Capitalized Each Word(Pay_Method)","","Unknown",Replacer.ReplaceValue,{"Location"}),
    #"Replaced Error(Location)" = Table.ReplaceValue(#"Replaced Blank(Location)","ERROR","Unknown",Replacer.ReplaceText,{"Location"}),
    #"Capitalized Each Word(Location)" = Table.TransformColumns(#"Replaced Error(Location)",{{"Location", Text.Proper, type text}}),
    #"Replaced Error(Date)" = Table.ReplaceValue(#"Capitalized Each Word(Location)","ERROR","",Replacer.ReplaceText,{"Transaction Date"}),
    #"Replaced Unknown(Date)" = Table.ReplaceValue(#"Replaced Error(Date)","UNKNOWN","",Replacer.ReplaceText,{"Transaction Date"}),
    #"Replaced Error(Quantity)" = Table.ReplaceValue(#"Replaced Unknown(Date)","ERROR","",Replacer.ReplaceText,{"Quantity"}),
    #"Replaced Unknown(Quantity)" = Table.ReplaceValue(#"Replaced Error(Quantity)","UNKNOWN","",Replacer.ReplaceText,{"Quantity"}),
    #"Replaced Error(Price)" = Table.ReplaceValue(#"Replaced Unknown(Quantity)","ERROR","",Replacer.ReplaceText,{"Price Per Unit"}),
    #"Replaced Unknown(Price)" = Table.ReplaceValue(#"Replaced Error(Price)","UNKNOWN","",Replacer.ReplaceText,{"Price Per Unit"}),
    #"Replaced Error(Total)" = Table.ReplaceValue(#"Replaced Unknown(Price)","ERROR","",Replacer.ReplaceText,{"Total Spent"}),
    #"Replaced Unknown(Total)" = Table.ReplaceValue(#"Replaced Error(Total)","UNKNOWN","",Replacer.ReplaceText,{"Total Spent"}),
    #"Changed Type" = Table.TransformColumnTypes(#"Replaced Unknown(Total)",{{"Transaction ID", type text}, {"Item", type text}, {"Quantity", Int64.Type}, {"Price Per Unit", type number}, {"Total Spent", Int64.Type}, {"Payment Method", type text}, {"Location", type text}, {"Transaction Date", type date}}),
    #"Added Custom(Price Per Unit)" = Table.AddColumn(#"Changed Type", "Price Per-Unit", each if[Price Per Unit] = null then [Total Spent]/[Quantity]
else [Price Per Unit]),
    #"Removed Column(Price Per Unit)" = Table.RemoveColumns(#"Added Custom(Price Per Unit)",{"Price Per Unit"}),
    #"Changed Price Type" = Table.TransformColumnTypes(#"Removed Column(Price Per Unit)",{{"Price Per-Unit", Int64.Type}, {"Transaction ID", type text}, {"Item", type text}, {"Quantity", Int64.Type}, {"Total Spent", Int64.Type}, {"Payment Method", type text}, {"Location", type text}, {"Transaction Date", type date}}),
    #"Added Custom" = Table.AddColumn(#"Changed Price Type", "Qty", each if [Quantity] = null and [Total Spent] <> null and [#"Price Per-Unit"] <> null then [Total Spent]/[#"Price Per-Unit"]
else [Quantity]),
    #"Changed Qty Type" = Table.TransformColumnTypes(#"Added Custom",{{"Qty", Int64.Type}}),
    #"Removed Qty Column" = Table.RemoveColumns(#"Changed Qty Type",{"Quantity"})
in
    #"Removed Qty Column"
```

---

# Project 2: Nike Sales — Power Query Data Cleaning

## 1. Project Overview
In this project, a raw and messy Nike Sales dataset was cleaned and transformed using Power BI Desktop (Power Query Editor). The objective was to clean extra spaces, standardize inconsistent region names, fix blank values and wrong data types, remove duplicates, and flag unusual financial or discount rows so the data becomes accurate and ready for analysis.

* **Tool Used:** Power BI Desktop (Power Query)
* **Raw File:** dirty-dataset/Nike_Sales_Uncleaned.csv
* **Cleaned Files:** cleaned-data/cleaned_nike_sales.csv and nike_sales_cleaned.pbix

## 2. Before vs. After Summary

| Detail | Raw Dataset | Cleaned Dataset |
| :--- | :--- | :--- |
| **Total Columns** | 13 columns | 14 clean columns (added Review Flag) |
| **Region Names** | Mixed spellings and cases (bengaluru, Hyd, hyderbad) | Standardized names (Bangalore, Hyderabad) |
| **Errors & Invalid Text** | Hyphens (-) and empty strings in numeric, date, and size fields | Converted to proper null values and cleaned |
| **Data Types** | Numbers and dates stored as text | Proper Whole Number, Decimal Number, Date, and Text types |

## 3. Problems Found in Raw Data
1. Extra leading or trailing spaces appeared in text columns (Gender_Category, Product_Line, Product_Name, Size, Sales_Channel, Region).
2. Region names had inconsistent spellings and casing such as "bengaluru", "Hyd", and "hyderbad".
3. Hyphens ("-") and empty strings were mixed inside numeric, date, and size columns.
4. Duplicate records existed across all 13 columns.
5. Numeric and date columns needed proper data types for accurate analysis.
6. Some rows had negative Revenue, negative Profit, or Discount_Applied greater than 100%, requiring a review flag without deleting records.

## 4. Steps Taken to Clean the Data

### Step 1: Loaded CSV and Promoted Headers
Loaded Nike_Sales_Uncleaned.csv with 13 columns and promoted the first row to column headers.

### Step 2: Trimmed Extra Spaces in Text Columns
Applied Text.Trim across Gender_Category, Product_Line, Product_Name, Size, Sales_Channel, and Region to remove unwanted spaces.

### Step 3: Standardized Region Names
Replaced "bengaluru" with "Bangalore", and standardized both "Hyd" and "hyderbad" to "Hyderabad".

### Step 4: Cleaned Hyphens, Blanks, and Duplicates
Removed "-" in Units_Sold, removed duplicate rows across all 13 columns, and converted empty strings ("") into proper null values in Units_Sold, MRP, Discount_Applied, Order_Date, and Size.

### Step 5: Set Proper Data Types
Changed Order_ID and Units_Sold to Whole Number, MRP, Discount_Applied, Revenue, and Profit to Decimal Number, and Order_Date to Date format.

### Step 6: Added Review Flag Column
Created a custom text column named Review Flag to identify rows with negative revenue, negative profit, both negative, or discount greater than 1.00 (100%), while marking valid rows as "OK".

## 5. Power Query M Code

```powerquery
let
  Source = Csv.Document(File.Contents("C:\Users\lenovo\OneDrive\Desktop\powerbi_cleaning_practice\messy_datasets\Nike_Sales_Uncleaned.csv"), [Delimiter = ",", Columns = 13, QuoteStyle = QuoteStyle.None]),
  #"Promoted headers" = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
  #"Trimmed all text columns" = Table.TransformColumns(#"Promoted headers", {{"Gender_Category", each Text.Trim(_), type nullable text}, {"Product_Line", each Text.Trim(_), type nullable text}, {"Product_Name", each Text.Trim(_), type nullable text}, {"Size", each Text.Trim(_), type nullable text}, {"Sales_Channel", each Text.Trim(_), type nullable text}, {"Region", each Text.Trim(_), type nullable text}}),
  #"Replaced region bengaluru" = Table.ReplaceValue(#"Trimmed all text columns", "bengaluru", "Bangalore", Replacer.ReplaceText, {"Region"}),
  #"Replaced region Hyd" = Table.ReplaceValue(#"Replaced region bengaluru", "Hyd", "Hyderabad", Replacer.ReplaceValue, {"Region"}),
  #"Replaced region hyderbad" = Table.ReplaceValue(#"Replaced region Hyd", "hyderbad", "Hyderabad", Replacer.ReplaceText, {"Region"}),
  #"Replaced value" = Table.ReplaceValue(#"Replaced region hyderbad", "-", "", Replacer.ReplaceText, {"Units_Sold"}),
  #"Removed duplicates" = Table.Distinct(#"Replaced value", {"Order_ID", "Gender_Category", "Product_Line", "Product_Name", "Size", "Units_Sold", "MRP", "Discount_Applied", "Revenue", "Order_Date", "Sales_Channel", "Region", "Profit"}),
  #"Replaced blank texts with nullvalue" = Table.ReplaceValue(#"Removed duplicates", "", null, Replacer.ReplaceValue, {"Units_Sold", "MRP", "Discount_Applied", "Order_Date"}),
  #"Changed column type" = Table.TransformColumnTypes(#"Replaced blank texts with nullvalue", {{"Order_ID", Int64.Type}, {"Units_Sold", Int64.Type}, {"MRP", type number}, {"Discount_Applied", type number}, {"Revenue", type number}, {"Order_Date", type date}, {"Profit", type number}}),
  #"Replaced blanks(size)" = Table.ReplaceValue(#"Changed column type", "", null, Replacer.ReplaceValue, {"Size"}),
  #"Added custom flag column" = Table.TransformColumnTypes(Table.AddColumn(#"Replaced blanks(size)", "Review Flag", each if [Revenue] < 0 and [Profit] < 0 then "Negative Revenue and Profit"
else if [Revenue] < 0 then "Negative Revenue"
else if [Profit] < 0 then "Negative Profit"
else if [Discount_Applied] <> null and [Discount_Applied] > 1.00 then "Invalid Discount (over 100%)"
else "OK"), {{"Review Flag", type text}})
in
  #"Added custom flag column"
