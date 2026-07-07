# ☕ Cafe Sales Data Pipeline: Automated ETL & Cleaning Tool

## 📌 Project Overview
This project is an automated Data Cleaning and ETL (Extract, Transform, Load) pipeline built entirely within Excel using **Power Query**. It is designed to take raw, messy point-of-sale (POS) data from a cafe and transform it into a clean, business-ready dataset while isolating corrupted records for manual audit. 

Instead of permanently deleting broken data, this tool routes errors into an **Exception Log**, ensuring a 100% auditable data trail.

## 🚀 Key Features & Skills Demonstrated
* **Automated Data Imputation:** Uses nested conditional logic to cross-reference a relational `menu.csv` table, automatically filling in missing item names based on unique price points without guessing overlapping values.
* **Error Trapping (Try/Otherwise):** Identifies corrupted numerical data (e.g., text strings in revenue columns) and flags them as `ERR_DATA_CORRUPT` without crashing the pipeline.
* **Pipeline Branching (Single Source of Truth):** Splits the raw data into two distinct output streams:
  * **Clean_Data:** Production-ready dataset for dashboards and reporting.
  * **Exception_Log:** An isolated table containing only the rows that require manual manager review.
* **Relational Mapping:** Connects factual transaction data with a static dimension table (Menu) to ensure pricing consistency.

## 🛠️ Tools & Technologies
* **Microsoft Excel** (Data storage and presentation)
* **Power Query / M-Code** (Data transformation, conditional logic, and pipeline automation)

## 🗂️ Project Structure
* `dirty_cafe_sales.csv`: The raw, uncleaned dataset containing missing values, impossible dates, and corrupted text.
* `menu.csv`: The reference table used to validate prices and impute missing items.
* `Data Cleaning Tool.xlsx`: The core application containing the Power Query connections and the final output tabs.
* `Data_Cleaned.csv`: The final, analysis-ready output.
* `Exception_Log.csv`: The isolated records that failed validation.

## ⚙️ How It Works (The Logic)
1. **Extraction:** Power Query imports the raw `dirty_cafe_sales.csv`.
2. **Transformation & Imputation:** * If an `Item` is `null` or `"Unknown"`, the system checks the `Price Per Unit`. If the price matches a unique item on the menu (e.g., $1.0 = Cookie), it imputes the value. Overlapping prices (e.g., Cake and Juice = $3.0) remain flagged as Unknown to preserve data integrity.
   * Total Spent is recalculated where possible to fix POS glitches.
3. **Validation & Routing:** * Rows with unrecoverable errors are tagged and routed to the Exception query.
   * Clean rows proceed to the main database.
4. **Loading:** Outputs are delivered to two separate, color-coded Excel worksheets.

## 🧪 Testing the Automation
This tool is fully dynamic. To test the pipeline:
1. Open the raw `dirty_cafe_sales.csv` file.
2. Add a new row at the bottom with intentionally broken data (e.g., type the word "ERROR" in the price column).
3. Save and close the CSV.
4. Open the `Data Cleaning Tool.xlsx` file and click **Refresh All** on the Data tab.
5. Watch the new broken row automatically route to the `Exception_Log` tab while keeping the `Clean_Data` tab pristine!
