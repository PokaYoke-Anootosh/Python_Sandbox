# 🛠️ PokaYoke Pandas Technical Assessment

**Dataset:** PokaYoke Agencies Global Aging (`df_ar`)  
**Objective:** Complete the following basic and intermediate Pandas challenges directly inside your Jupyter Notebook (`.ipynb`).

---

## Section 1: Data Inspection & Cleaning

* **Question 1.1:** Import the dataset 'PokaYoke Agencies Global Aging' from the Repository Poka_Yoke_Data_Factory as a dataframe 'df_ar':
https://github.com/PokaYoke-Anootosh/Poka_Yoke_Data_Factory.git

* **Question 1.2:** Write a command to inspect the first 5 rows and verify the data types of all columns in `df_ar`.

* **Question 1.3:** Write code to check the total count of missing (null/`NaN`) values across every column in the dataset. Which two columns have the highest number of missing values?

---

## Section 2: Custom Functions & Address Consolidation

* **Question 2.1:** Build a robust function named `Pick_Sec_if_No_Prim(df, PrimColname, SecColname, Header="Header1")` that evaluates your address columns row-by-row:
  * If the primary address is present, use it.
  * If the primary is missing/blank *but* the secondary address is present, use the secondary.
  * If **both** are missing or blank, return `None` (or blank).
  * Return the result as a formatted DataFrame using the dynamic `Header` argument.

* **Question 2.2:** Apply this function to create a consolidated address column named `"Final_Bill_Address"` in `df_ar` using `"Bill-to Address"` and `"Ship-to Address"`.

---

## Section 3: Conditional Logic & Derived Columns

* **Question 3.1:** Create a new column called `"Aging_Category"` based on the `"Risk Category"` column, ensuring all text strings are stripped of leading/trailing whitespaces and converted to uppercase.

* **Question 3.2:** Using the aging buckets (`Current`, `0 - 30 days`, `31 - 60 days`, `61 - 90 days`, `90+ days`), write a Pandas query or conditional check to isolate all rows where the `"90+ days"` balance is greater than `0`. How many high-risk overdue records are there?

---

## Section 4: Grouping & Aggregations

* **Question 4.1:** Group the dataset by `"Region"` and calculate the **total sum** of the `"Grand Total"` column for each region.

* **Question 4.2:** Create a multi-level summary table grouped by both `"Region"` and `"Risk Category"`, calculating both the **total sum** and the **average (mean)** of the `"Grand Total"` outstanding balances. 

---

## Section 5: Data Slicing & Auditing 

* **Question 5.1:** Positional Audit Sampling 

**Business Context:** External compliance regulators require a deterministic spot-check of the initial transaction log.

**Task:** Extract a clean sub-matrix consisting strictly of the first 15 records in the portfolio ledger, but truncate the view horizontally so that metadata fields prior to the company identifier and fields beyond the secondary shipping location are excluded.

* **Question 5.2:** Regional Risk Profiling 

**Business Context:** The regional credit committee needs a targeted audit of high-exposure accounts operating within the APAC corridor, restricted strictly to accounts flagged with elevated risk levels.

**Task:** Isolate all customer ledger entries originating from the "APAC" theater that carry an explicit "HIGH" risk classification. Your final view must only expose the customer's corporate title, risk classification, and their total financial exposure.

* **Question 5.3:** Targeted Portfolio Remediation

**Business Context:** Accounts receivable policy mandates that any single invoice with a grand total balance exceeding $100,000 must be programmatically tagged for expedited executive review.

**Task:** Programmatically target all rows in the ledger where the grand total exceeds $100,000 and dynamically inject or update a "Review Status" attribute to flag them as "Priority Audit". Confirm the exact count of accounts impacted by this rule.

