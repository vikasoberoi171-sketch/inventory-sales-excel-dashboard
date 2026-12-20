# 📦 Inventory, Sales & Working-Capital MIS Dashboard (Microsoft Excel)

> **Training Project — IICS Institute, New Delhi**  
> Built during my **Management Information Systems (MIS) & Full Stack Data Scientist Training at IICS (Indian Institute of Computer Science)** to automate purchase-to-sales reconciliation, stock ageing/sell-through tracking, and working-capital alerts in Microsoft Excel.

![Excel Dashboard Preview](excel_dashboard_preview.png)

---

## 📌 Business Problem
Small manufacturing and trading units record purchases and sales in separate bill registers, making it hard for managers to see:
- Which fast-moving SKUs are about to **stock out**?
- Which items are **dead stock** (zero sales)?
- How much **working capital** is locked inside slow-moving inventory?

In this project, I linked the raw **Purchase Register** and **Sales Register** into an automated, formula-driven **Excel MIS Report & Executive Dashboard** (`Inventory_Sales_MIS_Dashboard.xlsx`).

---

## 🛠️ Excel Features & Formulas Used
- **Multi-Sheet Relational Workbook:** `Executive_Dashboard`, `Stock_MIS_Report`, `Purchase_Register`, `Sales_Register`
- **Dynamic Aggregation:** `SUMIFS` to pull product-wise purchase quantities, purchase costs, sales quantities, and sales values from transaction registers
- **Automated MIS Status Flags:** Nested `IF` + `IFERROR` rules classifying every SKU into:
  - `FAST MOVING - REORDER` *(Sell-through ≥ 75%)*
  - `DEAD STOCK - CLEARANCE` *(Zero units sold)*
  - `EXCESS CAPITAL LOCKED` *(Unsold inventory value ≥ ₹1,00,000)*
  - `HEALTHY STOCK`
- **KPI Summary Cards & Conditional Formatting:** `COUNTIF`, `SUM`, and color-coded alert cells for instant executive review
- **Native Excel Charts:** Bar and column charts comparing Sell-Through % and Unit Gross Margin % across products

---

## 📊 Key Insights from the MIS Report

| Metric | Value |
|---|---|
| **Total Stock Purchased (Cost)** | ₹1,95,32,400 (₹1.95 Cr) |
| **Total Sales Revenue** | ₹89,24,020 (₹89.24 L) |
| **Gross Profit on Sold Goods** | ₹24,07,435 (₹24.07 L) |
| **Unsold Inventory Value (At Cost)** | ₹1,30,15,815 (₹1.30 Cr) |

1. **Working Capital Concentration (`FUEZ CAP`):** Accounts for **99.8% of purchase cost** but only **33.3% sell-through** — leaving **2,00,000 units (₹1.30 Cr)** locked in unsold stock. Procurement should pause bulk orders and switch to demand-linked batches.
2. **Dead Stock Alert (`ABS NAT`):** **200 units purchased, 0 units sold** — flagged automatically for clearance discounting.
3. **Urgent Re-order (`PVC RED` & `BLACK SAMI`):** `PVC RED` has **88% sell-through** with only **30 units left** (32% margin), and `BLACK SAMI` is at **77% sell-through** (38.9% margin). Both need replenishment to prevent stock-outs.
4. **Highest Unit Margin (`PP`):** Delivers a **40.0% gross margin** at 50% sell-through.

---

## 📂 Repository Files
```text
├── Inventory_Sales_MIS_Dashboard.xlsx   # Complete 4-sheet Excel workbook with live formulas & charts
├── excel_dashboard_preview.png          # Visual snapshot of the MIS summary & KPIs
├── stock_mis_summary.csv                # Reconciled SKU-level MIS output table
├── purchase_register.csv                # Clean purchase bills dataset
├── sales_register.csv                   # Clean sales bills dataset
└── README.md                            # Project documentation
```

---

## 👤 Author
**Vikas Singh** — *Aspiring Data Analyst & Data Scientist (Fresher)*  
- 🎓 Training: MIS & Full Stack Data Scientist Program — **IICS Institute, New Delhi**  
- 🔗 LinkedIn: [linkedin.com/in/vikas-singh-data](https://www.linkedin.com/in/vikas-singh-data/)  
- 📧 Email: vikasoberoi171@gmail.com
