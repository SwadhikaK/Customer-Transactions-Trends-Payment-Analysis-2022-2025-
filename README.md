# 📊 Customer Transactions Trends & Payment Analysis (2022--2025)

> **Tools:** Power BI | Excel | DAX | Power Query | Data Modeling  

A comprehensive Power BI dashboard analyzing digital and physical
customer transaction patterns across Indian banks from **2022 to
2025**.
This project highlights trends in UPI QR usage, card transactions, ATM
patterns, and category-wise bank performance.

## 📌 Project Overview

This dashboard provides an end-to-end view of how customers are shifting
across payment channels --- from traditional cash withdrawals to modern
digital platforms like UPI QR, Bharat QR, debit cards, and credit cards.

It helps banks, analysts, and decision-makers understand: - Growth and
adoption of digital payment channels - Customer behaviour trends over
time - Changing usage patterns of debit & credit cards - Declining
reliance on cash-based transactions - Bank category--wise market
participation

## 📂 Data Sources

**Sources & Timeline:**
- 📅 https://indiadataportal.com/p/reserve-bank-of-india/r/rbi-bankwise_atm_pos-in-mn-bx (2022-2025)

---

## ❓ Problem Statement
 The rapid shift toward digital payments in India has created new challenges for banks in understanding customer transaction behaviour across multiple channels. With the rise of UPI QR, declining ATM dependence, and changing debit and credit card usage patterns, banks require a unified analytical view to identify trends, evaluate channel performance, and make data-driven decisions.
However, transaction data is often scattered across different systems, time periods, and bank categories, making it difficult to:
- Track the shift from physical to digital channels
- Measure adoption of UPI QR vs. Bharat QR
- Understand online vs. offline card usage
- Compare transaction patterns across Public, Private, Foreign, Payment, and Small Finance Banks
- Monitor seasonal and monthly behaviour
- Evaluate long-term trends from 2022 to 2025

## 🧾 Attribute Details

| **Attribute Name** | **Data Type** | **Description** |
|--------------------|---------------|-----------------|
| BANK_ID | Text | Unique identifier for each bank in the dataset |
| DATE | Date | Transaction date (Year/Month/Day) used for time-series analysis. |
| Bank_Category | Text | Category of bank: Public, Private, Foreign, Payment, Small Finance. |
| Bank_Name | Text | Name of the bank associated with the transaction data|
| ATM Onsite | Integer | Number of transactions at onsite ATMs owned by the bank. |
| ATM Offsite |Integer | Number of transactions at offsite ATMs |
| POS | Integer | Total Point-of-Sale card transactions. |
| Micro ATM | Integer | Transactions conducted via Micro ATM devices |
| Bharat QR | Integer | Total Bharat QR payment transactions |
| UPI QR | Integer | Total UPI QR payment transactions |
| Credit Cards | Integer | Total number of credit cards issued |
| CC Trans Count | Integer | Total number of credit card transactions |
| CC Trans Amount | Currency | Amount of credit card transactions |
| CC Online Trans Count | Integer | Number of online credit card transactions |
| CC Online Trans Amount | Currency | Amount of online credit card transactions |
| CC Physical Trans Count| Integer | Number of Cashwithdraw by credit card transactions |
| CC Physical Trans Amount| Curreny | Amount of Cashwithdraw by credit card transactions |
| Debit Cards | Integer | Total number of Debit cards issued |
| DC Trans Count | Integer | Total number of Debit card transactions |
| DC Trans Amount | Currency | Amount of Debit card transactions |
| DC Online Trans Count | Integer | Number of online Debit card transactions |
| DC Online Trans Amount | Currency | Amount of online Debit card transactions |
| DC Physical Trans Count| Integer | Number of Cashwithdraw by Debit card transactions |
| DC Physical Trans Amount| Curreny | Amount of Cashwithdraw by Debit card transactions |

---

## 🧹 Data Preprocessing Steps

1. **Data Collection:**  
   Gathered data of Bankwise-atm-pos-card-statistics (2022–2025) from Indian Data Port.  

2. **Data Consolidation:**  
   Combined monthly Excel sheets, removed subtotals and redundant rows.  

3. **Automation (Macros):**  
   Automated repetitive formatting tasks like column alignment and styling.  

4. **Data Cleaning (Power Query):**  
   Filled missing values, standardized text formats, corrected data types.  

5. **Data Transformation:**  
   Added calculated flag columns and harmonized field names.  

6. **Data Integration:**  
   Appended cleaned datasets into a unified dataset of bankwise-atm-pos-card-statistics (2022-2025) for visualization.
   
## Key Features of the Dashboard

### 1️⃣ Digital Payments Overview

-   UPI QR is the most used digital channel across all banks.
-   Debit & credit cards show strong online adoption.
-   ATM usage is steadily declining.
-   Digital ratios show rising customer confidence in online payments.

### 2️⃣ QR Code Payments -- Bank Performance

-   UPI QR volumes dominate over Bharat QR.
-   Public & private banks lead QR adoption.
-   Merchant acceptance growth boosts UPI usage.
-   Smaller banks show consistent improvement.

### 3️⃣ Debit Card Insights

#### By Bank Category

-   Small Finance Banks: **21M**
-   Public Sector Banks: **19M**
-   Private Sector Banks: **15M**
-   Payment Banks: **10M**
-   Foreign Banks: **5M**

#### Monthly Behaviour

-   Peaks: **June, July, October, December**

#### Digital Ratio Trend

-   Minimal YoY improvement
-   2025 drop indicates customer shift toward UPI
-   Stagnation shows preference for QR over debit cards online

### 4️⃣ Credit Card Performance

-   Total volume exceeds **55M**
-   Growth across all bank categories
-   Strong online usage driven by rewards & digital behaviour
-   Monthly range: **4M--7M**

### 5️⃣ ATM & Physical Transactions

-   Online card transactions surpass ATM usage
-   ATM transactions declining year-over-year
-   2025 marks lowest usage
-   Onsite ATM networks still essential for certain customers

### 6️⃣ Dashboard Filters

-   Hierarchical filters: **Year → Quarter → Month**
-   Bank categories: Public, Private, Foreign, Payment, Small Finance
-   Flexible segmentation to explore user trends

## 📊 Customer Transactions Trends & Payment Analysis (2022--2025) Dashboard

<img width="938" height="510" alt="image" src="https://github.com/user-attachments/assets/8dae77a4-095d-4a49-894c-054755364e27" />



<img width="950" height="511" alt="image" src="https://github.com/user-attachments/assets/c264e4f4-4a54-4db7-834d-8a7f1636d54d" />


##📈 Summary

-   Digital payments rising across all banks
-   UPI QR dominates QR space
-   Debit & credit card online usage increasing
-   ATM transactions declining but still needed in some areas
-   Public & Private banks lead in most categories

##📘 Conclusion

- The analysis confirms a strong shift toward digital-first payment behaviour.
- UPI QR continues to lead growth, debit & credit cards show increasingonline usage, and ATM dependence continues to drop.
- Public and private sector banks maintain leadership, shaping India'sevolving payment ecosystem.

##📎 Repository Contents

-   Power BI .pbix file
-   Dataset (Excel / CSV)
-   README.md
-   Dashboard screenshots
-   Insights documentation

##🚀 How to Use

1.  Download the `.pbix` file\
2.  Open in Power BI Desktop\
3.  Apply filters to explore trends\
4.  Compare banks and channels

## 👩‍💻 Author

**Swadhika K**  
*Data Analyst | Power BI Developer*  

- 🌐 GitHub:  https://github.com/SwadhikaK/
- 💼 LinkedIn:https://www.linkedin.com/in/swadhikak/
- 📧 Email: swadhika1994@gmail.com


## 📚 Tags
`#PowerBI` `#DataAnalysis` `#MutualFunds` `#FinanceAnalytics`  
`#DAX` `#DataVisualization` `#ExcelPowerQuery`


##🤝 Contributions

Contributions are welcome --- submit issues or pull requests.

##⭐ Support

If this project helped you, give the repo a **star ⭐**!
