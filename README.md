 <div align="center">

<!-- PROJECT LOGO: Add your logo image URL here, above the title -->

<img width="100" height="100" alt="S-LOGO" src="https://github.com/user-attachments/assets/b98c277a-11ca-4b8e-b719-cb4a271d17d8" />


# ✦ STUDENT PERFORMANCE DASHBOARD ✦

### NEXT-GEN ACADEMIC & BEHAVIORAL ANALYTICS

**An Interactive Power BI Dashboard | Data Analytics Project**

<br>

![Power BI](https://img.shields.io/badge/POWER%20BI-DASHBOARD-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-ANALYTICS-0078D4?style=for-the-badge&logo=microsoft)
![Data Modeling](https://img.shields.io/badge/DATA-MODELING-4CAF50?style=for-the-badge)
![Analytics](https://img.shields.io/badge/DOMAIN-ACADEMIC%20%26%20BEHAVIORAL-70071B?style=for-the-badge)

<br>

**ACADEMIC PERFORMANCE** &nbsp; ◆ &nbsp; **STUDENT BEHAVIOR** &nbsp; ◆ &nbsp; **ATTENDANCE ANALYTICS**

<br>

*“Data tells the story of every student — a good dashboard makes sure someone listens.”*

</div>

---

# ◈ 01 — PROJECT INTRODUCTION

## 📌 Overview

The **Student Performance Dashboard** is an interactive two-page Business Intelligence project developed using Microsoft Power BI.

The dashboard integrates student scores, attendance records, and behavioral data into a unified analytical report. It enables school administrators to monitor academic performance, analyze attendance patterns, understand behavioral trends, and identify students who may need additional academic support.

The project demonstrates practical skills in data modeling, DAX calculations, KPI development, data visualization, and interactive dashboard design.

### 🎯 Project Vision

To transform raw educational data into meaningful insights through an interactive and professionally designed Power BI dashboard.

---

# ◈ 02 — PROJECT AT A GLANCE

<div align="center">

| PROJECT COMPONENT | DETAILS |
|:---:|:---:|
| 📊 Report Pages | **02** |
| 🗂️ Model Tables | **06** |
| 🎓 Academic Analytics | **01 Page** |
| 🧭 Behavioral Analytics | **01 Page** |
| 🛠️ Platform | **Microsoft Power BI** |
| 📅 Dashboard Design | **1920 × 1080** |

</div>

---

# ◈ 03 — BUSINESS PROBLEM & OBJECTIVES

## 🎯 Problem Statement

Schools maintain academic scores, attendance, and behavioral records in separate datasets. Analyzing these records individually makes it difficult to identify performance patterns and understand student progress.

This project addresses the challenge by combining these datasets into a unified Power BI dashboard.

### Project Objectives

- Monitor student academic performance.
- Analyze subject-wise and class-wise average scores.
- Track pass rate and attendance percentage.
- Identify top and bottom-performing students.
- Monitor behavioral patterns and alerts.
- Analyze positive and negative behavior trends.
- Provide interactive filtering using Class, Section, Subject, and Term.
- Present insights through professional visualizations.

---

# ◈ 04 — DASHBOARD SHOWCASE

## 🎓 PART A — ACADEMIC ANALYTICS

<div align="center">

### PAGE 01 — ACADEMIC PERFORMANCE

<!-- ADD YOUR ACADEMIC PAGE SCREENSHOT HERE -->

<img width="579" height="330" alt="PG-1" src="https://github.com/user-attachments/assets/d80dfd14-0e7f-45b5-a35e-94db6c07b369" />


*Academic performance, student ranking, subject comparison, and attendance insights.*

</div>

### 📊 What This Page Delivers

| VISUALIZATION | CHART TYPE | ANALYTICAL PURPOSE |
|---|---|---|
| Total Students | KPI Card | Displays total student count |
| Pass Rate | KPI Card | Measures academic success |
| Average Score % | KPI Card | Tracks overall academic performance |
| Attendance % | KPI Card | Monitors student attendance |
| Average Score by Subject and Class | Clustered Column Chart | Compares academic performance |
| Grade Distribution | Donut Chart | Displays exam grade distribution |
| Trend by Term | Line Chart | Tracks performance over terms |
| Top & Bottom Students | Data Table | Displays student rankings |

### 🎛️ Interactive Slicers

- Class
- Section
- Subject
- Term

---

## 🧭 PART B — BEHAVIORAL ANALYTICS

<div align="center">

### PAGE 02 — STUDENT BEHAVIOR

<!-- ADD YOUR BEHAVIORAL PAGE SCREENSHOT HERE -->

<img width="579" height="330" alt="PG-2" src="https://github.com/user-attachments/assets/218c492c-8d2e-406a-9ca0-d3e60523ca86" />

*Behavior monitoring, sentiment analysis, attendance tracking, and behavioral trends.*

</div>

### 🔍 What This Page Delivers

| VISUALIZATION | CHART TYPE | ANALYTICAL PURPOSE |
|---|---|---|
| Behavior Count | KPI Card | Tracks behavioral records |
| Positive Behavior % | KPI Card | Measures positive behavior share |
| Behavior Alerts | KPI Card | Highlights records requiring attention |
| Attendance % | KPI Card | Monitors attendance |
| Behavior Count by Class | Clustered Column Chart | Compares behavior across classes |
| Behavior Type Distribution | Donut Chart | Analyzes behavior categories |
| Monthly Behavior Trend | Area Chart | Tracks behavior over time |
| Key Insights Panel | Text Panel | Displays analytical findings |

### 💡 Dashboard Insights

- Positive and negative behavior distribution.
- Most frequent behavioral categories.
- Class-wise behavioral comparison.
- Monthly behavioral trends.
- Attendance-related insights.

*Note: Insights are based on the current dataset and selected dashboard filters.*

---

# ◈ 05 — DATASET ARCHITECTURE

## 🗂️ Data Model Information

The Power BI data model contains six major components.

| MODEL COMPONENT | ROLE |
|---|---|
| Students | Student information and class details |
| Scores | Academic exam records |
| Attendance | Daily attendance information |
| Behavior | Behavioral records and sentiment |
| Calendar | Date dimension for trend analysis |
| MeasureTable | Centralized DAX measures and KPIs |

---

# ◈ 06 — PROJECT WORKFLOW

## 🔄 End-to-End Analytics Pipeline

```text
         RAW STUDENT DATA
                |
                ▼
       ┌────────────────────┐
       │   DATA COLLECTION  │
       │     CSV Files      │
       └─────────┬──────────┘
                 |
                 ▼
       ┌────────────────────┐
       │   DATA MODELING    │
       │ Tables & Relations│
       └─────────┬──────────┘
                 |
                 ▼
       ┌────────────────────┐
       │  DAX CALCULATIONS  │
       │   KPIs & Measures  │
       └─────────┬──────────┘
                 |
          ┌──────┴──────┐
          ▼             ▼
   ┌────────────┐ ┌─────────────┐
   │ ACADEMIC   │ │ BEHAVIORAL  │
   │ ANALYTICS  │ │ ANALYTICS   │
   └─────┬──────┘ └──────┬──────┘
         |               |
         └───────┬───────┘
                 ▼
       ┌────────────────────┐
       │ INTERACTIVE REPORT │
       │ SLICERS & VISUALS  │
       └─────────┬──────────┘
                 |
                 ▼
       EDUCATIONAL INSIGHTS
```

---

# ◈ 07 — TECHNOLOGY STACK

| TECHNOLOGY | APPLICATION |
|---|---|
| Microsoft Power BI Desktop | Dashboard development |
| Power Query | Data transformation |
| DAX | Analytical calculations |
| Data Modeling | Relationships and data organization |
| CSV | Dataset format |
| Fluent 2 Theme | Dashboard styling |
| GitHub | Project hosting and documentation |

### ⚡ Core Power BI Concepts

- Data Transformation
- Data Modeling
- DAX Measures
- KPI Development
- Interactive Slicers
- Data Visualization
- Dashboard Navigation
- Analytical Reporting

---

# ◈ 08 — ANALYTICAL CAPABILITIES

## 📈 Business Intelligence Insights

**01 — Academic Performance**

Understand student scores and pass rate.

**02 — Subject Intelligence**

Compare academic results across subjects.

**03 — Student Ranking**

Identify top and bottom-performing students.

**04 — Attendance Analytics**

Monitor attendance percentage and absent days.

**05 — Behavioral Intelligence**

Understand behavior types and sentiment distribution.

**06 — Monthly Trend Analysis**

Explore changes in behavior over time.

**07 — Class-Level Comparison**

Analyze academic and behavioral performance across classes.

---

# ◈ 09 — KEY PROJECT FEATURES

| FEATURE | DESCRIPTION |
|---|---|
| Interactive Dashboard | Two analytical report pages |
| KPI Monitoring | Student, score, attendance, and behavior metrics |
| Dynamic Filtering | Class, Section, Subject, and Term |
| Academic Analytics | Subject and class comparisons |
| Behavioral Analytics | Behavior distribution and trends |
| Student Ranking | Top and bottom student performance |
| Attendance Analysis | Attendance percentage and absent days |
| Consistent UI | Professional 1920 × 1080 dashboard layout |

---

# ◈ 10 — PROJECT STRUCTURE

```text
Student-Performance-Dashboard/
│
├── Student_Performance_Dashboard.pbix
│
├── Icons/
│   ├── Academic page.png
│   └── Behavioral page.png
│
├── assets/
│
├── README.md
│
└── LICENSE
```

*Update this structure if your actual repository contains additional folders or files.*

---

# ◈ 11 — HOW TO RUN THE PROJECT

## 🚀 Getting Started

**Step 01 — Clone the Repository**

```bash
git clone https://github.com/chandkhimani/Student-Performance-Dashboard-Power-BI.git
```

**Step 02 — Open the Project Folder**

```bash
cd Student-Performance-Dashboard-Power-BI
```

**Step 03 — Open Power BI File**

Open the `.pbix` file using Microsoft Power BI Desktop.

**Step 04 — Refresh Data**

If Power BI requests data source paths, configure them and refresh the report.

**Step 05 — Explore the Dashboard**

Navigate between Academic and Behavioral pages and use the available slicers.

---

# ◈ 12 — SKILLS DEMONSTRATED

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Calculations-0078D4?style=flat-square)
![Data Cleaning](https://img.shields.io/badge/Data-Cleaning-70071B?style=flat-square)
![Data Modeling](https://img.shields.io/badge/Data-Modeling-4CAF50?style=flat-square)
![Visualization](https://img.shields.io/badge/Data-Visualization-FC5A0A?style=flat-square)

</div>

- Data Analytics
- Power BI
- Power Query
- DAX Calculations
- Data Modeling
- Business Intelligence
- KPI Development
- Dashboard Design
- Data Visualization
- Analytical Thinking

---

# ◈ 13 — FUTURE ENHANCEMENTS

- Attendance-focused analytical page.
- Teacher performance analysis.
- Advanced student performance forecasting.
- Additional behavioral trend analysis.
- Drill-through student profiles.
- Automated data refresh.
- More advanced academic KPIs.

---

# ◈ 14 — ABOUT THE DEVELOPER

<div align="center">

## 👩‍💻 CHAND KHIMANI

### BCA FINAL YEAR STUDENT

**Data Analytics | Power BI | Business Intelligence**

Currently exploring Data Analytics and building practical projects to strengthen my knowledge of data visualization, analytical thinking, and business intelligence.

**Academic Mentor:** Mr. Girish Gondaliya

**Project:** Student Performance Dashboard

**Location:** India

</div>

---

# ◈ 15 — ACKNOWLEDGEMENTS

I would like to express my sincere gratitude to **Mr. Girish Gondaliya** for his valuable guidance, encouragement, and support throughout this learning journey.

I am also thankful to the learning resources and communities that helped me develop my understanding of Power BI and Data Analytics.

**Learning Resources:**

- [Microsoft Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Microsoft DAX Documentation](https://learn.microsoft.com/en-us/dax/)
- [Microsoft Learn — Power BI](https://learn.microsoft.com/en-us/training/powerplatform/power-bi)
- [DAX Guide](https://dax.guide/)
- [Power BI Community](https://community.fabric.microsoft.com/)

---

<div align="center">

# ✨ THANK YOU FOR VISITING! ✨

### Every student has potential.
### Every number has a meaning.
### Every insight creates an opportunity.

**BUILT WITH PASSION • POWERED BY DATA • CREATED WITH POWER BI**

<br>

### — CHAND KHIMANI —

**BCA Final Year | Aspiring Data Analyst**

<br>

![Made With](https://img.shields.io/badge/Made%20With-❤️%20%26%20Power%20BI-E91E63?style=for-the-badge)

*Thank you for taking the time to explore my work!*

</div>

---

<div align="center">

<sub>STUDENT PERFORMANCE DASHBOARD | POWER BI PROJECT</sub>

</div>
