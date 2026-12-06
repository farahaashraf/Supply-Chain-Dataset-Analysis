# 📊 Cable Factory Supply Chain Analysis

### Egypt Cable Factory: Supply Chain Intelligence
### DEPI Data Analysis Graduation Project

## 📌 Project Overview

This project analyzes the end-to-end supply chain of an Egyptian cable manufacturing and export factory using **Power BI**.

The factory kept five years of operational data in **13 separate files**. We cleaned and connected them in one data model and built a **five-page interactive dashboard** that shows where the supply chain performs well and where it loses time and money.

The goal is to identify operational inefficiencies, monitor key performance indicators (KPIs), and provide actionable insights to improve inventory management, production efficiency, supplier performance, and delivery operations.

<img width="1389" height="781" alt="Overview" src="https://github.com/user-attachments/assets/2bc18371-2b70-4d8a-a8f2-f18fa0a473b3" />

## 🏁 Key Results

| Area | Result |
|---|---|
| Revenue | **$339.7M** from **3,754 confirmed orders** (cancelled orders excluded) |
| Growth | Revenue grew from **$50.7M (2021)** to **$82.6M (2025)**, about **+63%** |
| Products | **LV armoured cable** brings in about **45%** of revenue |
| Markets | Export is about **37%** of revenue from about **30%** of orders |
| Production | **97%** plan attainment on completed orders and **89%** overall equipment effectiveness (OEE) |
| Quality | Line D scrap is **8.5% on the night shift** vs **4.5% by day** |
| Delivery | **79%** of completed shipments arrive on time; sea freight is delayed **2.4 days** per shipment vs **0.5 days** for trucks |
| Export paperwork | **78%** of export document sets are complete |
| Procurement | **54%** of purchase orders arrive late; rejection rate is only about **0.2%** |
| Inventory | **LSHF Compound** holds about **253 days** of cover vs about **100 days** across materials |

**Main message:** production is on plan. The time and money are lost in transport, export paperwork, supplier lead times, and overstock.

## 📂 Dataset Description

**Dataset:** Cable Factory Supply Chain Dataset

The dataset represents supply chain operations from **January 2021 to December 2025**, covering five years of manufacturing and export activities.

It includes 13 interconnected CSV files containing information about customers, suppliers, raw materials, production, inventory, purchasing, shipments, and market prices.

### Data Sources

| Dataset | Rows (raw) | Description |
|---|---|---|
| Customers | 92 | Customer information, locations, and market segments |
| Suppliers | 19 | Supplier details, lead times, and reliability |
| Raw_Materials | 12 | Raw material specifications and reorder points |
| Material_Prices | 720 | Historical raw material prices |
| Products | 38 | Manufactured cable products and categories |
| Customer_Orders | 3,876 | Customer orders and sales transactions |
| Production_Orders | 3,185 | Manufacturing and production activities |
| Shipments | 5,133 | Shipping and delivery operations |
| Export_Documents | 1,940 | Export documentation and transactions |
| Purchase_Orders | 1,409 | Raw material procurement activities |
| Inventory | 720 | Monthly inventory levels and stock management |
| Exchange_Rates | 60 | Monthly USD to EGP exchange rates |
| Ref_WB_Annual_Prices | 16 | World Bank commodity price benchmarks |

The factory produces **38 cable products across five product families**, including low-voltage power cables, medium-voltage cables, overhead transmission lines, control cables, and solar DC cables.

## 🎯 Project Objectives

- Analyze overall supply chain performance.
- Monitor production efficiency and customer demand.
- Evaluate supplier performance and procurement activities.
- Identify inventory shortages and stock management issues.
- Analyze shipment and delivery performance, including export documents.
- Examine raw material price trends and their impact on operations.
- Develop an interactive Power BI dashboard to support data-driven decisions.

## 🔄 Project Workflow

1. **Collect:** load the 13 CSV files into Power BI.
2. **Clean:** profile and fix the data in Power Query.
3. **Model:** build a star-schema data model with a shared Calendar table.
4. **Measure:** write DAX measures for the KPIs.
5. **Visualize:** design a five-page interactive dashboard.
6. **Recommend:** turn the findings into prioritized actions.

## 🧹 Data Preparation (Power Query)

All cleaning was done in Power Query, so it repeats automatically when the data is refreshed.

**Cleaning principles:** fix what is certain, flag what is suspicious, and leave meaningful blanks alone.

| Table | Issue found | Treatment |
|---|---|---|
| Customer_Orders | 26 duplicate rows | Removed (3,876 to 3,850 orders) |
| Customer_Orders | 116 dates in `dd/mm/yyyy`, the rest `yyyy-mm-dd` | Parsed each format explicitly |
| Customer_Orders | 38 negative quantities | Converted to absolute values |
| Customer_Orders | 23 unit prices exactly 10 times too high | Recalculated from the order value |
| Customer_Orders | 192 blank payment terms | Filled from the customer's default terms |
| Customers | Inconsistent market type and country spelling | Market type derived from country (Egypt = Domestic, otherwise Export) |
| Shipments | 75 delivery dates with a time component | Kept the date only |
| Shipments | 75 shipments delivered before the ship date | Kept and flagged |
| Production_Orders | 95 rows with an invalid production line | Filled from the product's own line |
| Production_Orders | 31 orders ending before they start; 26 with scrap above 20% | Kept and flagged for review |
| Purchase_Orders | Duplicates, mixed date formats, negative quantities, price spikes | Removed, parsed, corrected |
| Inventory | 10 blank closing-stock values | Recalculated from opening, received and consumed stock |
| Export_Documents | HS codes read as numbers (`8544.60` became `8544.6`) | Set as text |

**Validation checks:** no orphan keys, the FX rate on each order matches the exchange-rate table, and quantity times price reconciles to the order value.

## 🧩 Data Model

The model is a **star schema** with two groups of tables that meet at a shared **Calendar** table:

- **Sales and operations:** Customers and Products feed Customer_Orders, which feeds Shipments and Production_Orders. Shipments feeds Export_Documents.
- **Procurement:** Suppliers and Raw_Materials feed Purchase_Orders, Inventory and Material_Prices.

**Modelling decisions:**

- All relationships are one-to-many with single-direction filters.
- There is no direct link between Products and Production_Orders, because it created ambiguous filter paths.
- The Calendar-to-Shipments relationship is inactive. Ship-date analysis uses a measure with `USERELATIONSHIP`.

## 📐 DAX Measures

Measures are kept in a dedicated `_measure` table and cover:

- **Sales:** revenue, confirmed orders, quantity, cancellation rate
- **Production:** plan attainment, scrap %, cycle days, machine downtime, OEE (availability, performance, quality)
- **Logistics:** on-time delivery %, average delay, freight cost, freight cost per ton
- **Procurement and inventory:** purchase order value, late PO %, supplier delay, days of cover, closing inventory value

Revenue measures count **confirmed orders only**. On-time delivery is the share of completed shipments (delivered or delayed) that arrived without delay.

## 📊 Dashboard Pages

| Page | Question it answers | Main visuals |
|---|---|---|
| **1. Executive Overview** | How is the business doing? | KPI cards, revenue by year, product family and market type, monthly pattern |
| **2. Sales & Customers** | Who buys what? | Monthly revenue, revenue by conductor, top customers, countries, payment terms |
| **3. Production & Quality** | Do we produce on plan, and how good is it? | Scrap by line and shift, cycle days, planned vs produced, OEE table |
| **4. Logistics & Export** | Do shipments and paperwork arrive on time? | Delay reasons, delay by carrier, document delay map, export document issues |
| **5. Procurement & Inventory** | Do we have the materials we need? | Supplier delay, purchase order value, days of cover, inventory value |

Each page has slicers and buttons (year, domestic or export, customer segment) that filter the whole page.

<!-- Add your dashboard screenshots to an images/ folder and uncomment the lines below. -->
<!--
![Executive Overview](images/01_overview.png)
![Sales & Customers](images/02_sales.png)
![Production & Quality](images/03_production.png)
![Logistics & Export](images/04_logistics.png)
![Procurement & Inventory](images/05_procurement.png)
-->

## 💡 Key Insights

- **Sales:** revenue grew every year, and the largest customer is only 12.7% of revenue, so customer concentration is low. Dependence on one product (LV armoured cable) is higher.
- **Production:** output is close to plan. The one warning is Line D, where night-shift scrap is almost double the day shift. 26 orders exceed 20% scrap.
- **Logistics:** sea freight is about five times worse than trucks per shipment. Trucks cause the most delay cases only because they carry about 70% of shipments. Documentation problems (LC discrepancy, inspection hold, missing certificate of origin) are a second avoidable cause.
- **Procurement:** the problem is supplier timing, not quality. Hebei Steel Wire averages 6.7 days late (about 15 days in 2024).
- **Inventory:** overstock is a bigger issue than shortage. Only 5 shortage records exist, all in 2021.

## ✅ Recommendations

| Priority | Action |
|---|---|
| **P1** | Prevent documentation delays with a pre-shipment checklist and an early LC review |
| **P1** | Manage supplier lead times with a scorecard, starting with Hebei Steel Wire and Arabian Smelting Co. |
| **P1** | Investigate the 26 orders above 20% scrap and the Line D night shift |
| **P2** | Reduce transport delays: reserve trucking capacity and add longer buffers for sea routes |
| **P2** | Rebalance inventory by lowering reorder levels, starting with LSHF Compound |
| **P2** | Improve data capture with input validation at order and purchasing entry |

## ⚠️ Limitations

- This is an analytical project built on a supplied dataset, not a deployment at a real factory.
- Some reference data (exchange rates and material prices) is labelled approximate or simulated, so results show patterns and not audited financial figures.
- The analysis is descriptive. Some shipment weights and freight costs were left blank instead of estimated.
- The recommendations come from the analysis and have not been tested in operations.

## 🔮 Future Work

- **Phase 1:** row-level security, scheduled refresh, and a composite supplier score.
- **Phase 2:** forecasting for revenue, demand and inventory, automated anomaly alerts, and what-if scenarios.

## 🛠️ Tools & Technologies

- **Power BI:** Data visualization and interactive dashboards
- **Power Query:** Data cleaning and transformation
- **DAX:** KPI calculations and business metrics
- **Data Modeling:** Star schema and relationships between datasets
- **Excel / CSV:** Data sources and initial exploration
- **Google Drive:** Shared CSV links used as the data source
- **GitHub:** Version control and project documentation

## 📈 Deliverables

1. Cleaned and transformed supply chain datasets.
2. Relational data model connecting supply chain operations.
3. Interactive five-page Power BI dashboard with key performance indicators.
4. Business insights and recommendations for improving supply chain efficiency.
5. Project documentation (Word) and a presentation.

## 🗂️ Repository Structure

```
├── Cable_Factory_CSV_Files/                    # The 13 source CSV files
├── Meta Data- Cable Factory Supply Chain.xlsx  # Dataset metadata
├── Power BI report (.pbix)                     # Data model, measures and dashboard
├── Documentation                               # Project documentation (Word)
├── Presentation                                # Graduation project presentation
├── images/                                     # Dashboard screenshots
└── README.md
```

## ▶️ How to Open the Dashboard

1. Install **Power BI Desktop** (Windows).
2. Download the `.pbix` file. If it arrives as a ZIP file, rename the extension to `.pbix`.
3. Open it in Power BI Desktop.
4. To refresh the data, go to **Home → Transform data → Data source settings** and make sure each CSV link is reachable. Choose **Anonymous** credentials for the Google Drive links.

## 👥 Team Members

- Farah Ashraf Mahmoud
- Reem Ragab Mahmoud
- Mohamed Zakaria Youssef
- Mohamed Essmat Mohamed
- Ayman Ahmed Shawky
- Michael Mark Gergis

## 🎓 Project Information

**Program:** Digital Egypt Pioneers Initiative (DEPI)  
**Track:** Professional Data Analysis  
**Project Type:** Graduation Project  
**Industry:** Supply Chain Analytics  
**Dashboard Tool:** Microsoft Power BI

---

*This project is developed as part of the DEPI Data Analysis training program to apply data cleaning, modeling, analytical thinking, and business intelligence skills to a realistic manufacturing supply chain scenario.*
