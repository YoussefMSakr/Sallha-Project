# Sallha-Project
# 📞 Salla Call Center Performance Dashboard  
### KPIs & Insights | February – April 2022  

---

## 📊 Project Overview
An **interactive Power BI dashboard** built to analyze the **Salla Call Center performance**,  
tracking key metrics related to efficiency, customer experience, and agent productivity.  
The dashboard provides actionable insights into call volume, handling rate, abandonment trends, and overall team performance.

---

## 🎯 Objectives
- Monitor **call center performance** over time.
- Evaluate **agent productivity** and efficiency.
- Identify trends in **call handling and abandonment**.
- Enhance **forecast accuracy** and optimize staffing.

---

## 🧱 Data Model
The data model follows a **star schema** containing:
| Table | Description |
|--------|-------------|
| `Fact_Calls` | Contains call details (offered, handled, abandoned, ASA, etc.) |
| `Dim_Agent` | Agent information and team structure |
| `Dim_Project` | Project or campaign details |
| `Dim_Date` | Calendar table for monthly and MoM analysis |

---

## 📈 Key Performance Indicators (KPIs)
| KPI | Description |
|------|--------------|
| **Total Calls Offered** | All incoming calls received by the center |
| **Total Calls Handled** | Calls successfully answered by agents |
| **Total Calls Abandoned** | Calls disconnected before being answered |
| **Abandon Rate %** | Ratio of abandoned to offered calls |
| **Forecast Accuracy %** | Precision of predicted vs. actual calls |
| **Avg ASA (sec)** | Average Speed of Answer in seconds |
| **Efficiency %** | Handled Calls ÷ Offered Calls × 100 |

---

## 🧩 Dashboard Pages
### 1️⃣ **Landing Page**
- Project introduction  
- Navigation buttons for: KPIs • Insights • Why-Analysis  

### 2️⃣ **Performance Overview**
- Overview of **forecast accuracy**, **efficiency**, and **average ASA**  
- Monthly trend lines for abandon calls and ASA  
- Top 3 agents by **answer time**  
- Comparison between **offered vs handled calls**

### 3️⃣ **Agent Insights**
- Ranking of agents by handled calls  
- Performance breakdown by **project (A | B | C)**  
- Monthly efficiency and abandon-rate analysis  
- Filters for **Month • Agent • Project**

### 4️⃣ **Why-Analysis**
- Root-cause visualization for abandoned calls  
- Flow chart linking **agents → projects → abandon reasons**

---

## ⚙️ Tools & Techniques
- **Microsoft Power BI Desktop**
- DAX – Calculated Measures & KPI Indicators  
- Power Query for Data Transformation  
- Advanced Visuals (Trend Lines, Donut Charts, Tree Maps)

---

## 💡 Business Insights
- Abandon rate peaked at **2.1 % in March**, then improved to **0.5 % in April**.  
- **Forecast accuracy reached 90 %**, showing strong prediction alignment.  
- **Agent Huda** and **Dina** consistently among top performers.  
- Overall **efficiency ≈ 98–99 %**, indicating stable call handling capacity.

---

## 🧠 Future Enhancements
- Integration with live call data via API for real-time monitoring.  
- Predictive modeling for forecasting call volumes.  
- Automated agent performance alerts.

---

## 👨‍💻 Author
**Major General Data Analyst / Youssef Sakr**  
