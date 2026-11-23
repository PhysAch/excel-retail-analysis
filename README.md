# 🛒 Retail Sales Analysis (Excel & Power Query)

**Author:** Ahmad Cheshmbrah  
**Last Updated:** 2026-11-23  
**Dataset Source:** [UCI Online Retail Dataset](https://archive.ics.uci.edu/ml/datasets/online+retail) (Raw data via [GitHub](https://raw.githubusercontent.com/nyangweso-rodgers/Data_Analytics/main/Datasets/online-retail.csv))

![Dashboard Preview](reports/dashboard_preview.png)

## 📌 Project Overview
This project focuses on analyzing a real-world transactional dataset to uncover actionable business insights for an online retail company. The objective is to take raw, unstructured data and transform it into a clean, reliable model to evaluate sales performance, identify top-performing products, and assess regional markets.

The final deliverable is a comprehensive, interactive **Excel Dashboard** designed for executive stakeholders to monitor key performance indicators (KPIs) and make data-driven decisions.

## 📊 Dataset & Data Loading Strategy
The dataset contains all transactions occurring between 01/12/2010 and 09/12/2011 for a UK-based online retail store (~540,000 rows). 

**Data Loading Strategy:** 
Because the data must be imported into Excel via Power Query, a local copy of the dataset is provided in `data/raw/online-retail.csv`. If you clone this repository, ensure the file remains in this exact directory, as Power Query requires a static file path to refresh the data successfully.

## 🧹 Data Cleaning & Transformation (Power Query)
The raw dataset contained several real-world anomalies typical of transactional data. The following cleaning steps were applied in Power Query to ensure data integrity:
- **Cancelled Orders:** Filtered out invoices starting with 'C'.
- **Returns/Negative Quantities:** Removed rows with `Quantity <= 0` to ensure accurate revenue calculation.
- **Invalid Prices:** Removed rows with `UnitPrice <= 0`.
- **Feature Engineering:** Created a `TotalRevenue` column (`Quantity * UnitPrice`) and extracted `Year` and `Month` dimensions from the `InvoiceDate` for time-series analysis.
- **Data Types:** Ensured precise data types (e.g., Decimal for monetary values) to prevent aggregation errors.

## 🛠️ Tools & Technologies
- **Microsoft Excel** (Environment)
- **Power Query** (ETL - Extract, Transform, Load)
- **Pivot Tables & Charts** (Data Aggregation)
- **Slicers & Timeline** (Interactive UI)


## 🔍 Key Analysis Performed
- **Revenue KPIs:** Calculated Total Revenue, Total Orders, and Average Order Value (AOV).
- **Monthly Trend:** Analyzed revenue fluctuations across different months to identify peak sales periods.
- **Top Products:** Identified the top 10 revenue-generating products.
- **Regional Performance:** Evaluated sales distribution across different countries to highlight key markets.
---
## 📂 Project Structure
```text
excel-retail-analysis/
│
├── data/
│   └── raw/
│       └── online-retail.csv      # Raw dataset (Required for Power Query)
│
├── excel/
│   └── Retail_Analysis.xlsx       # Main interactive dashboard file
│
├── reports/
│   └── (Dashboard images will be saved here)
│
├── .gitignore
└── README.md
```
## 🗺️ Project Roadmap
- [x] **Phase 1: Setup** (Repository structure, data sourcing)
- [x] **Phase 2: Data Cleaning (Power Query)** - Handling missing values, filtering negative quantities/returns.
- [x] **Phase 3: Feature Engineering** - Creating Total Revenue, extracting Month/Year.
- [x] **Phase 4: KPI Definition** - Total Revenue, Total Orders, AOV.
- [x] **Phase 5: Pivot Tables & Analysis** - Aggregating by Country, Product, Time.
- [x] **Phase 6: Interactive Dashboard** - Final UI design.

## 🚀 How to Use
1. Clone the repository to your local machine.
2. Navigate to the `excel/` folder and open `Retail_Analysis.xlsx`.
3. If prompted with a security warning about external data connections, click **"Enable Content"**.
4. Go to the **Data** tab and click **"Refresh All"** to ensure the latest data is loaded from the `data/raw/` folder.
5. Explore the dashboard using the interactive Slicers.

## 👤 Author
**Ahmad Cheshmbrah**  
*Physics MSc |  Data Analyst*

- **LinkedIn:** [linkedin.com/in/ahmad-cheshmbrah](https://www.linkedin.com/in/ahmad-cheshmbrah)
- **GitHub:** [@PhysAch](https://github.com/PhysAch)
- **Email:** ahmad.che.1996@gmail.com
- **Location:** Mashhad, Iran