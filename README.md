# Sales Dataset Cleaning: Fixing 10+ Data Quality Issues in Excel

## 📌 Executive Summary

I cleaned a messy retail sales dataset (MMK pricing, five regions) in Excel so it could support reliable revenue and delivery analysis. The biggest finding: the original Total Sales column was unusable (gross sales ÷ ~2,500, with no discounts applied), so I rebuilt it from Quantity, Price and Discount.

## Key Highlights

* **Unreliable Total Sales:** the original equals Quantity × Price ÷ 2,500 on every row tested, with discounts ignored. I rebuilt it in MMK with discounts applied.
* **Invalid records:** 126 rows with zero or negative quantity and no total were flagged Excluded, not deleted.
* **Delivery data:** 180 rows with impossible Delivery_Days (-1) were flagged Invalid. Blank values were kept as missing.

---

## 🗂️ Dataset & Methodology

* **Source & Scope:** `sale_dirty_dataset`, 1,300 rows, 1 January 2020 to 23 July 2023
* **Tools Used:** Excel (IF, ISNUMBER, FIND, MID, DATEVALUE, PROPER, TRIM, COUNTIF)
* **Data Preparation:**
  * Converted text dates to real dates (mm/dd/yyyy)
  * Removed "MMK" text so prices became numeric
  * Standardized region spelling ("bago" vs "Bago")
  * Filled blank text fields with "Unknown" and left blank ratings blank
  * Treated blank Discount_% values as 0 when recalculating totals

---

## 🔍 Key Insights & Findings

### 1. The original Total Sales column could not be trusted

* **Finding:** It equals Quantity × Price ÷ 2,500, which suggests USD at a fixed rate, with no discount applied.
* **Before and after:** ![Original and recalculated totals](visuals/total_sales.png)
* **Business Impact:** Reporting from it would have understated revenue and mixed currencies.

### 2. Zero and negative quantities were invalid, not returns

* **Finding:** They had empty totals, while genuine returns would show negative totals.
* **Before and after:** ![Valid and Excluded quantity flags](visuals/quantity_flag.png)
* **Business Impact:** Converting them to positives would have added sales that never happened.

### 3. Delivery_Days contained impossible values

* **Finding:** -1 values with no delivery date to verify them.
* **Before and after:** ![Delivery_Days check](visuals/delivery_days.png)
* **Business Impact:** Left in, they would drag down average delivery time.

---

## 💡 Strategic Recommendations

1. **Label units and currencies in the source system:** → *Expected impact: no more unexplained totals*
2. **Capture delivery date instead of just delivery days:** → *Expected impact: errors become verifiable*
3. **Make Discount_% mandatory (0 if none):** → *Expected impact: removes the blank-discount assumption*

---

## 📂 Repository Structure

* `data/` — original dirty file and cleaned file
* `Data_Cleaning_Log` — sheet with each issue, action and reason
* `visuals/` — before-and-after screenshots
* `README.md` — this write-up
