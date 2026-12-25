# Urbancart — Discount Cap & Profit Analysis

This repository contains the Excel workbook, findings notes, and documentation analyzing the impact of applying a **20% Discount Cap** (`0.2`) on Urbancart's sales, profit, and margins.

## Repository Files
* **`FSA-XL-B1_S417_Pavithra.B.xlsx`** — Main Excel workbook containing the source data and the Summary Table (uses Excel structured table references like `Table1[...]`).
* **`Findings_Notes_Pavithra B .docx`** — Detailed analysis notes, assumptions, and observations.
* **`README.docx`** — Formatted Word version of the project overview.
* **`README.md`** — Quick overview displayed on the GitHub homepage.

## Summary of Key Results
* **Discount Cap:** `0.2` (20%)
* **Lines Re-priced:** `1,393`
* **Key Assumption:** Sales quantity remains the same at the higher price.
* **Best-case Result:** Profit rises from `286,397` to `505,588` (`+219,191`), moving margin to about `20.09%`.
* **Caveat / Conservative Case:** Customers may buy less if discounts are capped; even with some lost sales above the 20% discount cap, profit is still modeled to rise by about `135,376` .

## How to View the Workbook
Please download and open **`FSA-XL-B1_S417_Pavithra.B.xlsx`** in **Microsoft Excel** to view live formulas and recalculated values. Opening it directly in Google Sheets may cause `#ERROR!` because Google Sheets does not support Excel structured table references (`Table1[Profit]`, etc.).

For the complete formatted write-up, refer to **`README.docx`** and **`Findings_Notes_Pavithra B.docx`**.
