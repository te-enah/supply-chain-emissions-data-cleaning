# Supply Chain Greenhouse Gas Emission Factors Analysis

## 📌 Project Overview
This project focuses on cleaning, restructuring, and preparing a complex, industrial Economic-Input-Output (EIO) greenhouse gas emissions dataset. The goal was to transform a heavily corrupted raw file into a standardized database ready for corporate supply chain carbon footprint modeling.

## 🛠️ Data Cleaning Process & Tech Stack
* **Tool Used:** Google Sheets / Excel
* **Alphanumeric Standardization:** Structured and sorted mixed industry codes (NAICS/BEA) to preserve text labels while ensuring logical A-to-Z ordering.
* **Text Parsing & Regex:** Utilized Find & Replace with advanced criteria to strip out redundant text patterns (e.g., `, purchaser price`) to isolate pure, usable emission units (kg/2018 USD).
* **Data Alignment & Quality Assurance:** Resolved severe data fragmentation issues, including manual pipe-delimited (|) string parsing, filling blank spaces with aligned structural values, and executing complete data integrity checks across all columns to prevent row misalignment.

## 📊 Next Steps & Business Application
With the dataset fully cleaned, it is structurally primed to be integrated with corporate financial ledgers to calculate Scope 3 upstream supply chain emissions by deflating modern expenditures back to 2018 USD baselines.



https://github.com/user-attachments/assets/e931c0ed-f8de-4678-a198-d2b6421ea32d



