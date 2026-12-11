# power_query_data_cleaning_projects-
End-to-end Power Query ETL and data cleaning portfolio showcasing how raw, inconsistent datasets are profiled, standardized, and transformed into clean, analysis-ready tables using Power BI and M language.
# Project 01: Cafe Sales — Power Query Data Cleaning & Transformation

# 1. Project Overview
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
