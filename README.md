# Credit Card Fraud Detection Dashboard

An end-to-end Power BI analytics solution designed to ingest, model, and visualize credit card transaction data. This dashboard isolates financial crime patterns, tracks critical risk metrics, and empowers security teams with actionable insights to mitigate structural fraud vulnerabilities.

---

## 🚀 Key Achievements & Impact
* **Baseline Detection:** Identified a **28% to 30% baseline fraud rate** across thousands of rows of historical transaction data.
* **Vector Isolation:** Pinpointed **Card Not Present (CNP)** online transactions as the primary fraud vector.
* **Granular Tracking:** Enabled real-time isolation of peak fraudulent periods segmented by month, geography (state level), and merchant profiles.

---

## 🛠️ Technical Toolkit
* **Analytics Platform:** Power BI Desktop / Power BI Service
* **Data Modeling & Calculations:** Data Analysis Expressions (DAX)
* **Visualizations:** Interactive Line, Donut, Stacked Bar charts, and custom filter matrices
* **Core Skills Utilized:** Advanced DAX Engineering, Data Segmentation, Trend Isolation, Dashboard UI/UX Design

---

## 🧠 Core Features & Architecture

### 📑 Advanced DAX Engineering
Leveraged advanced DAX formulas to build dynamic, high-impact Key Performance Indicators (KPIs) and risk classification tables:
* **Complex Data Segmentation:** Used `SUMMARIZE` and `TOPN` functions to create performance-optimized table summaries focusing on high-risk accounts.
* **Conditional Metrics:** Engineered conditional counts and calculations to automatically flag and segment critical risk thresholds.

### 📊 Pattern & Trend Isolation
Built intuitive, interactive visualizations to translate complex transaction logs into security strategy:
* **Vector Tracking:** Isolated the primary fraud vectors (such as CNP e-commerce transactions).
* **Temporal & Spatial Analytics:** Mapped peak fraudulent activity periods by month and localized anomalies by state.

### 🔍 Risk Mitigation Insights (Dynamic Drill-Down)
Implemented a dynamic filter panel designed for security and risk operations teams to slice data by:
* **Merchant Profiles:** Drill down into specific high-volume merchants (e.g., *Flipkart*).
* **Geographic Risk:** Filter by state-level risk exposure.
* **Transaction Categories:** Monitor specific threat sectors including *Apparel*, *E-commerce*, and *Electronics*.

---

## 📂 Repository Structure
```text
├── Data/                 # Sample or anonymized transaction datasets
├── Models/               # Data model schemas or PBIT templates (if applicable)
├── Credit_Card_Fraud_Dashboard.pbix  # Main Power BI file
└── README.md             # Project documentation
