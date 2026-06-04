# End-to-End Supply Chain Performance and Delivery Risk Analysis

* **Recommended GitHub Repository Name:** `supply-chain-performance-risk-analysis`
* **Recommended Description:** `End-to-end data analytics pipeline (Python + SQL + Excel) evaluating supply chain performance, late delivery risks, and profit leakage to prioritize operations fixes by commercial impact.`

**Author:** Shivam Kumar  
**Project Type:** Python + SQL + Excel Analyst Pipeline  
**Primary Goal:** Identify where delivery risk is destroying commercial value, then prioritize fixes by business impact.

Hi there! I'm **Shivam Kumar**, and this is my portfolio project analyzing supply chain performance and delivery risk. 

I built this project to demonstrate how a data analyst can connect raw operational supply chain data with financial impact. The project spans **Python** (for data cleaning and engineering), **MySQL** (for deep-dive analytical queries), and **Excel** (for creating a stakeholder-ready dashboard).

---

## 📊 Dashboard Preview

![Supply Chain Dashboard](assets/dashboard_output.png)
*A preview of the final interactive Excel dashboard, which displays core KPIs, trends, and risk segmentations.*

---

## 🎯 Project Overview & Business Problem

In many companies, logistics teams look at delivery times (SLAs) while finance teams look at sales and profit—but they rarely analyze them together. This creates major blind spots:
1. **Hidden Risk:** A region might look highly profitable, but have a high rate of late deliveries that threatens future customer retention.
2. **Margin Leakage:** Offering high discounts can boost top-line revenue but completely destroy bottom-line profit margins.
3. **VIP Customer Exposure:** If our highest-value customer segments are facing constant shipping delays, we risk losing our most valuable accounts.

This project creates a unified view to help managers make data-backed, risk-aware decisions.

---

## 📈 Key Insights I Discovered (SQL & Python Results)

After running the cleaning script and SQL queries, here are the actual findings from the dataset:

* **The High-Level Baseline:** Across **180,516 records**, the business generated **$33.05M in Net Revenue** and **$3.97M in Profit**. However, the overall **Late Delivery Rate is a massive 57.28%**, with an average delay of **0.57 days**.
* **The "First Class" Shipping Issue:** In both **Western Europe** and **Central America**, First Class shipping has a **100% late delivery rate** (on $843k and $793k of net revenue respectively). Customers are paying extra for expedited shipping, but operational bottlenecks mean they *never* receive it on time.
* **Profit Leakage & Unprofitability:** **18.72% of all orders are unprofitable** (running at a loss). Late orders also show slightly lower profit per order compared to on-time orders ($21.59 vs $22.50).
* **Top Revenue Categories:** **Fishing** ($6.23M net revenue, 12.14% profit margin) and **Cleats** ($3.98M net revenue, 12.42% margin) are our largest categories, both maintaining healthy performance.

---

## 🔧 Project Structure & Deliverables

* `README.md` — This file, containing my personal project writeup and key insights.
* `requirements.txt` — Python libraries needed to run the notebook.
* `assets/` — Images and screenshots of the dashboard.
* `dashboard/` — Contains `supply_chain_performance_delivery_risk_dashboard.xlsx`.
* `data/` — Ignored in Git due to file sizes, but contains raw and cleaned CSVs.
* `docs/` — Supporting files detailing the backend logic:
  * [metric_definitions.md](file:///d:/Data%20Science%20and%20Analytics%20with%20Gen%20AI/PROJECT%20SECTION/PYTHON%20+SQL+EXCEL%20PIPELINE/Project/End-to-End%20Supply%20Chain%20Performance%20&%20Delivery%20Risk%20Analysis/docs/metric_definitions.md) — What each KPI means.
  * [data_validation_checks.md](file:///d:/Data%20Science%20and%20Analytics%20with%20Gen%20AI/PROJECT%20SECTION/PYTHON%20+SQL+EXCEL%20PIPELINE/Project/End-to-End%20Supply%20Chain%20Performance%20&%20Delivery%20Risk%20Analysis/docs/data_validation_checks.md) — SQL data quality guardrails.
  * [decision_memo.md](file:///d:/Data%20Science%20and%20Analytics%20with%20Gen%20AI/PROJECT%20SECTION/PYTHON%20+SQL%20+EXCEL%20PIPELINE/Project/End-to-End%20Supply%20Chain%20Performance%20&%20Delivery%20Risk%20Analysis/docs/decision_memo.md) — My executive summary and recommendations.
* `notebooks/` — [supply_chain_cleaning_feature_engineering.ipynb](file:///d:/Data%20Science%20and%20Analytics%20with%20Gen%20AI/PROJECT%20SECTION/PYTHON%20+SQL+EXCEL%20PIPELINE/Project/End-to-End%20Supply%20Chain%20Performance%20&%20Delivery%20Risk%20Analysis/notebooks/supply_chain_cleaning_feature_engineering.ipynb) (the Python data pipeline).
* `sql/` — [supply_chain_analysis.sql](file:///d:/Data%20Science%20and%20Analytics%20with%20Gen%20AI/PROJECT%20SECTION/PYTHON%20+SQL+EXCEL%20PIPELINE/Project/End-to-End%20Supply%20Chain%20Performance%20&%20Delivery%20Risk%20Analysis/sql/supply_chain_analysis.sql) (MySQL query pack).

---

## ⚙️ How To Run

1. **Install Python libraries:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Download the Data:** Download the raw dataset from Kaggle ([DataCo Smart Supply Chain Dataset](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-database)) and place the CSV as `data/DataCoSupplyChainDataset.csv`.
3. **Run the Python Pipeline:** Execute the Jupyter notebook in `notebooks/` to clean the raw data and export `data/Clean_supply_chain.csv`.
4. **Run SQL Queries:** Load the cleaned CSV into MySQL as `clean_supply_chain` and run `sql/supply_chain_analysis.sql` to execute the scorecard and diagnostics.
5. **Explore the Dashboard:** Open `dashboard/supply_chain_performance_delivery_risk_dashboard.xlsx` to view the pivot tables, metrics, and trends.

---

## 🧠 Key Learnings & Challenges

* **Handling File Encodings:** The raw dataset threw errors when reading with standard UTF-8 in Pandas. I had to identify that it was using `latin1` encoding and handle it accordingly.
* **SQL CTEs & Window Functions:** I learned how to use SQL Window Functions like `LAG` to calculate Month-over-Month growth trends and cumulative percentages for customer Pareto (80/20 rule) analysis.
* **Managing Large Files in Excel & Git:** Since the dataset contains over 180k rows, Excel files get very heavy (~82MB). To keep the repository clean, I added a `.gitignore` to avoid pushing large CSVs and documented how to link the dataset externally.
