# 💰 Bank Loan Finance Domain Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoft&logoColor=white)
![Finance](https://img.shields.io/badge/Domain-Finance%20%26%20Banking-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

An end-to-end interactive Power BI dashboard built on a real-world **Bank Loan dataset** — analyzing loan applications, funded amounts, repayment behavior, good vs bad loans, interest rates, and borrower profiles across multiple dimensions.

---

## 📌 Project Overview

This project analyzes a bank's loan portfolio to help stakeholders monitor lending performance, track monthly trends, identify risk (bad loans), and understand borrower behavior. The dashboard is designed across **4 report pages** with KPIs tracked on both **MTD (Month-To-Date)** and **MOM (Month-Over-Month)** basis.

---

## 🖥️ Dashboard Pages

### 1️⃣ Introduction
Project overview and navigation page introducing the dashboard purpose, domain context, and page structure.

---

### 2️⃣ Summary
High-level loan portfolio health snapshot with Good Loan vs Bad Loan analysis.

| Visual | Description |
|--------|-------------|
| KPI Cards | Total Loan Applications, MTD & MOM Loan Applications |
| KPI Cards | Total Funded Amount, MTD & MOM Funded Amount |
| KPI Cards | Total Received Amount, MTD & MOM Received Amount |
| KPI Cards | Avg Interest Rate, MTD & MOM Interest Rate |
| KPI Cards | Avg DTI (Debt-to-Income), MTD & MOM DTI |
| Donut Chart | Good Loan % vs Bad Loan % |
| Card Visual | Good Loan — Applications, Funded Amount, Received Amount |
| Card Visual | Bad Loan — Applications, Funded Amount, Received Amount |
| Table | Loan Status breakdown — Applications, Funded, Received, MTD values, Avg Interest Rate, Avg DTI |
| Slicers | Address State, Grade, Purpose |

---

### 3️⃣ Overview
Trend and distribution analysis across borrower demographics and loan characteristics.

| Visual | Description |
|--------|-------------|
| Area Chart | Monthly Loan Applications trend |
| Shape Map | State-wise Loan Applications (geographic distribution) |
| Donut Chart | Loan Applications by Term (36 months vs 60 months) |
| Bar Chart | Loan Applications by Employment Length |
| Bar Chart | Loan Applications by Purpose (debt consolidation, credit card, home improvement, etc.) |
| Treemap | Loan Applications by Home Ownership (Rent / Own / Mortgage) |
| Dynamic Slicer | Select Measure (switch between Applications, Funded Amount, Received Amount) |
| Slicers | Address State, Grade, Purpose |

---

### 4️⃣ Details
Granular loan-level data table for deep-dive analysis.

| Visual | Description |
|--------|-------------|
| Detailed Table | Loan ID, Purpose, Home Ownership, Grade, Sub Grade, Issue Date, Funded Amount, Interest Rate, Installment, Received Amount |
| Slicers | Address State, Grade, Purpose |

---

## 🗂️ Data Model

```
Loan Applications (Fact Table)
    ├── Date Table       → Time intelligence (MTD, MOM, YTD)
    ├── Address State    → Geographic dimension
    ├── Grade/Sub-Grade  → Risk classification dimension
    └── Purpose          → Loan purpose dimension
```

- Central fact table contains all loan-level records
- **Date Table** created using `CALENDAR()` DAX function for MTD/MOM calculations
- Relationships built on foreign keys for state, grade, and purpose dimensions

---

## 🧹 Data Cleaning Steps

Performed in **Power Query Editor:**

- Removed duplicate loan records
- Handled null/missing values in interest rate, DTI, and employment fields
- Corrected data types — dates, numeric amounts, percentage fields
- Standardized state name formats for map visual compatibility
- Validated loan status categories (Fully Paid / Charged Off / Current)

---

## 📐 Key DAX Measures

```dax
-- Total Loan Applications
total_loan_appl = COUNT(loan_data[id])

-- MTD Loan Applications
MTD_loan_appl = TOTALMTD(COUNT(loan_data[id]), Dates[Date])

-- MOM Loan Applications
MOM_loan_appl = 
    DIVIDE(
        [MTD_loan_appl] - [PMTD_loan_appl],
        [PMTD_loan_appl]
    )

-- Total Funded Amount
total_funded_amt = SUM(loan_data[loan_amount])

-- MTD Funded Amount
MTD_funded_amt = TOTALMTD(SUM(loan_data[loan_amount]), Dates[Date])

-- Average Interest Rate
avg_interest_rate = AVERAGE(loan_data[int_rate])

-- Average DTI
avg_DTI = AVERAGE(loan_data[dti])

-- Good Loan Percentage
good_loan_per = 
    DIVIDE(
        CALCULATE(COUNT(loan_data[id]), loan_data[loan_status] IN {"Fully Paid", "Current"}),
        COUNT(loan_data[id])
    )

-- Bad Loan Percentage
bad_loan_per = 
    DIVIDE(
        CALCULATE(COUNT(loan_data[id]), loan_data[loan_status] = "Charged Off"),
        COUNT(loan_data[id])
    )
```

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|------|-------|
| Power BI Desktop | Dashboard development & publishing |
| Power Query Editor | Data cleaning & transformation (ETL) |
| DAX | MTD, MOM, KPI measures, Good/Bad loan logic |
| Data Modeling | Star schema, date table, relationships |

---

## 💡 Key Business Insights

- Tracked **MTD vs MOM trends** across all KPIs to identify monthly lending performance shifts
- Segmented loans into **Good Loans** (Fully Paid / Current) vs **Bad Loans** (Charged Off) for risk monitoring
- Identified **top loan purposes** — debt consolidation dominates application volume
- Analyzed **borrower profiles** by employment length, home ownership, and credit grade
- **State-wise map** highlights geographic concentration of loan applications
- **60-month term loans** vs 36-month split reveals borrower repayment preference

---

## 📁 Repository Structure

```
📦 Finance-Domain-Analytics-Dashboard
 ┣ 📄 SOURABH__BHATTACHARYA_FINANCE_DOMAIN.pbix   ← Power BI file
 ┣ 📄 README.md                                    ← Project documentation
```

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   ```
2. Open the `.pbix` file in **Power BI Desktop**
3. Navigate through pages: Introduction → Summary → Overview → Details
4. Use slicers (State, Grade, Purpose) to filter dynamically

> **Requirements:** Power BI Desktop (free) — [Download here](https://powerbi.microsoft.com/desktop/)

---

## 👤 Author

**Parth Patoliya**  
Data Analyst | Power BI Developer  
📧 [Gmail](#) | 💼 [LinkedIn](#) | 🐙 [GitHub](#) | 🗂️ [Project Portfolio](#)

---

⭐ If you found this project helpful, give it a star!
