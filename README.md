
# ✈️ Airline Occupancy & Revenue Optimization

_🚀 Analyzing aircraft occupancy rates and pricing strategies to improve profitability and operational efficiency._

---

## 📘 Proejct Overview

_This project focuses on analyzing airline operations to identify opportunities for increasing seat occupancy and optimizing revenue per seat.
Using SQLite for data management and Python for analysis and visualization, the study evaluates occupancy rates, pricing variations, and class-wise profitability across multiple aircraft models._

A full analytics pipeline was designed using:
- 🧮 **SQLite** for data management  
- 🐍 **Python** for data manipulatioin and analysis 
- 📊 **Visualization** using python libraries (Matplotlib + Seaborn) 

---

## 🎯 Business Problem
- The airline company is facing challenges such as:
    - Stricter environmental regulations increasing operational costs.
    - Higher flight taxes and fuel prices reducing profit margins.
    - Labor shortages leading to increased labor costs.
- To sustain profitability, the company needs to improve its occupancy rate and develop an effective pricing strategy that attracts customers while maintaining margins.

---

## 🧠 Project Objectives

1. **Increase Occupancy Rate** – Identify underperforming aircraft and improve seat utilization.
2. **Optimize Pricing Strategy** – Analyze class-wise pricing (Economy, Business, Comfort) to balance affordability and profit.
3. **Enhance Customer Experience** – Use data-driven insights to improve flight demand and loyalty.
4. **Boost Profitability** – Simulate how incremental occupancy improvements affect total revenue.

---

## 🧰 Tools & Technologies  
| Category | Tools Used |
|-----------|-------------|
| **Database** | SQLite |
| **Data Analysis** | Python |
| **Libraries Used** | pandas, sqlite3, matplotlib & seaborn|
| **Version Control** | Git & GitHub |

---

## 🏗 Project Structure

```

airline-data-analysis/
│
├── README.md
├── Airlines - Problem Statement.pdf
├── Airlines Occupancy and Revenue Optimization Report.pdf
│
├── data/
│   └── travel.zip
│
└── notebook/                 
    └── airlines_data_analysis.ipynb

```

---

## 🧹 Data Cleaning & Preparation
Performed in Python to ensure consistency and reliability of data analysis:
1. **Data Extraction:** Imported multiple tables (flights, aircrafts, tickets, bookings, boarding passes) from the SQLite database.
2. **Data Inspection:** Used df.info() and df.describe() to check structure, nulls, and outliers.
3. **Data Integration:** Merged multiple relational tables (e.g., aircrafts with tickets) for holistic analysis.
4. **Data Transformation:** Standardized column names and converted datatypes where necessary.
5. **Derived Metrics:**
    - Calculated average fare per aircraft and class type.
    - Computed occupancy rate = booked seats / total seats.
    - Estimated revenue gain if occupancy improves by 10%.

---

## 📊 Data Analysis & Insights
**✈️ Basic Analysis**
- Identified aircrafts with more than 100 seats and calculated actual capacity utilization.
- Visualized ticket bookings and total revenue over time — found a rising trend between June and July.
- Compared average fares by aircraft and class (Economy, Business, Comfort).

**💺 Occupancy & Revenue Optimization**
- Found the aircraft SU9 had the highest total revenue due to lower fare and higher occupancy.
- Aircraft CN1 had the lowest total revenue, possibly due to limited facilities and low fares.
- Simulated 10% occupancy increase → projected noticeable revenue improvement.

---

## 📈 Key Visualizations
- **Line Charts:** Booking and revenue trends over time.
- **Bar Charts:** Average fare per class across aircrafts.
- **Comparison Plots:** Occupancy and total revenue correlation.

---

## 💡 Business Recommendations
- **Revise Pricing Strategy:** Adjust fares per aircraft class—avoid extreme low or high pricing.
- **Optimize Underperforming Routes:** Reallocate capacity from low-demand aircrafts.
- **Promote Balanced Offers:** Encourage early booking and bundled discounts.
- **Improve Customer Experience:** Maintain service quality while optimizing cost.
- **Focus on Occupancy Growth:** A 10% increase in occupancy significantly improves yearly revenue.

---

## 🚀 Future Work
- Build a predictive model to estimate booking demand by route and season.
- Add interactive dashboard (Power BI) for management visualization.

---

## 👤 Author & Contact
**Anmol Virdi**  
📧 Email: [anmolvirdi.av@gmail.com](mailto:anmolvirdi.av@gmail.com)  
🔗 LinkedIn: [anmol-virdi-bb4706186](https://www.linkedin.com/in/anmol-virdi-bb4706186/)