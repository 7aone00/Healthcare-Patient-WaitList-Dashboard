# 🏥 Healthcare Patient Wait List Dashboard
> An end-to-end Power BI dashboard analyzing patient wait lists across Irish hospitals (2018–2021)

![Dashboard Preview](<لقطة شاشة 2026-04-13 122028.png>)

---

## 📌 Project Overview

This project analyzes **patient wait list data** from Irish hospitals, covering both **Inpatient** and **Outpatient** cases across 78 medical specialties from January 2018 to March 2021.

The dashboard provides healthcare administrators and analysts with actionable insights into waiting time trends, case type distributions, and specialty-level performance.

---

## 🎯 Business Objectives

- Track the **current vs. previous year** wait list volumes
- Identify **which specialties** have the highest patient backlog
- Analyze **age group and time band** distributions
- Monitor **monthly trends** for Inpatient, Day Case, and Outpatient categories

---

## 📊 Dashboard Pages

### 1. Summary Page
| Visual | Description |
|--------|-------------|
| KPI Cards | Latest Month vs. PY Latest Month Wait List |
| Donut Chart | Wait List split by Case Type |
| Stacked Bar Chart | Wait List by Time Band & Age Profile |
| Top 5 Table | Top 5 Specialties by Wait List |
| Line Chart | Monthly Trend — Inpatient/Day Case vs. Outpatient |

### 2. Detailed Page
- Grid view with full drill-down capability
- Filters: Specialty, Case Type, Age Profile, Time Band

---

## 🗂️ Dataset

| File | Description | Rows |
|------|-------------|------|
| `Op_WL 2018.csv` | Outpatient Wait List 2018 | ~83K |
| `Op_WL 2019.csv` | Outpatient Wait List 2019 | ~80K |
| `Op_WL 2020.csv` | Outpatient Wait List 2020 | ~85K |
| `Op_WL 2021.csv` | Outpatient Wait List 2021 | ~23K |
| `IN_WL 2018.csv` | Inpatient Wait List 2018 | ~55K |
| `IN_WL 2019.csv` | Inpatient Wait List 2019 | ~52K |
| `IN_WL 2020.csv` | Inpatient Wait List 2020 | ~58K |
| `IN_WL 2021.csv` | Inpatient Wait List 2021 | ~16K |
| `Mapping_Specialty.csv` | Specialty to Group mapping | 78 |

**Total Records: ~452,000 rows**

---

## 🔧 Tools & Technologies

- **Power BI Desktop** — Data modeling, DAX, Visualization
- **Power Query (M Language)** — Data transformation & cleaning
- **DAX** — Calculated measures

---

## ⚙️ Data Transformation Steps

1. Loaded all CSV files via **Folder connector**
2. Standardized column names across all files
3. **Appended** Inpatient files into one table
4. **Appended** Outpatient files into one table
5. **Appended** both into `All_data` master table
6. Applied **Trim** on `Time_Bands` to fix spacing issues
7. Replaced **null** in `Case_Type` with `Outpatient`
8. Created **relationship** between `All_data` and `Mapping_Specialty`

---

## 📐 Data Model

```
Inpatient  ──┐
              ├──► All_data (*) ──────► (1) Mapping_Specialty
Outpatient ──┘
```

---

## 🧮 Key DAX Measures

```dax
-- Latest Month Wait List
Latest Month Wait List = 
CALCULATE(
    SUM(All_data[Total]),
    All_data[Archive_Date] = MAX(All_data[Archive_Date])
)

-- PY Latest Month Wait List
PY Latest Month Wait List = 
CALCULATE(
    SUM(All_data[Total]),
    All_data[Archive_Date] = EDATE(MAX(All_data[Archive_Date]), -12)
)

-- Average Wait List
Avg Wait List = AVERAGE(All_data[Total])

-- Median Wait List
Median Wait List = MEDIAN(All_data[Total])
```

---

## 📈 Key Insights

- 📊 **709K** patients on the latest month wait list
- 📉 **640K** same month previous year — an increase of ~11%
- 🏥 **72%** of cases are Outpatient
- ⏳ **18+ Months** band has the highest average wait across all age groups
- 🔬 **Paediatric Dermatology** has the highest Top 5 wait list count (168)

---

## 🚀 How to Use

1. Clone or download this repository
2. In Power BI Desktop, load the CSV files with the **Folder connector**
3. Apply the transformation steps and DAX measures described above
4. Refresh the data

---

## 📁 Repository Structure

```
📦 Healthcare-Patient-WaitList-Dashboard
 ┣ 📄 Op_WL 2018.csv … Op_WL 2021.csv   Outpatient wait lists
 ┣ 📄 IN_WL 2018.csv … IN_WL 2021.csv   Inpatient wait lists
 ┣ 📄 Mapping_Specialty.csv              Specialty to group mapping
 ┣ 🖼️ لقطة شاشة 2026-04-13 122028.png    Dashboard screenshot
 ┗ 📄 README.md
```
