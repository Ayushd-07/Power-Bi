<div align="center">

# 🎓 Student Performance Analytics Dashboard

### 📊 Academic Overview • Behavior & Attendance • Student Profile • Tooltips

<img src="https://img.shields.io/badge/POWER_BI-Interactive_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
<img src="https://img.shields.io/badge/EDUCATION-Analytics-1F3A8A?style=for-the-badge">
<img src="https://img.shields.io/badge/REPORT-3_Pages_+_Tooltip-0078D4?style=for-the-badge">

**🎓 Student Data → 📈 Academic KPIs → 🧩 Student Insights → 💡 Better Decisions**

</div>

---

## ✨ Project Overview

The **Student Dashboard** is a Power BI report created to explore student performance, attendance, and behavior in one interactive report. It brings together scores, attendance, and behavior records so teachers and administrators can review academic results, spot attendance and behavior patterns, and look closely at an individual student.

The report is organized into three main pages plus a tooltip page:

- 📊 **Academic Overview:** Score and attendance KPIs, score comparison, term-wise trend, and a student table.
- 🧭 **Behavior & Attendance:** Behavior types, attendance patterns, and breakdowns across classes and sections.
- 👤 **Student Profile:** A detailed view of one student's scores, attendance, and behavior.
- 💬 **Tooltips:** A custom tooltip page that shows extra detail when hovering over a chart.

> 💡 **Main Power BI File:** `Student_dashboard.pbix`

---

## 🖼️ Dashboard Preview

### 📊 Page 1: Academic Overview

<p align="center">
<img src="Output/1.%20Academic%20Overview.png" alt="Academic Overview Dashboard" width="100%">
</p>

A high-level view of academic performance through KPI cards and interactive visuals.

**Key elements:**
- 🔢 KPI cards for headline metrics
- 📊 Column chart for score comparison
- 📈 Line chart for term-wise trend
- 🍩 Donut charts for distribution
- 📋 Student table
- 🎛️ Slicers for filtering

### 🧭 Page 2: Behavior & Attendance

<p align="center">
<img src="Output/2.%20Behavior%20%26%20Attendance.png" alt="Behavior and Attendance Dashboard" width="100%">
</p>

Focuses on how students behave and how regularly they attend.

**Key elements:**
- 🔢 KPI cards for attendance and behavior
- 📊 Bar and column charts for comparisons
- 📋 Detail table
- 🎛️ Slicers for filtering

### 👤 Page 3: Student Profile

<p align="center">
<img src="Output/3.%20Student%20Profile.png" alt="Student Profile Dashboard" width="100%">
</p>

Gives a detailed look at a single student.

**Key elements:**
- 🔢 KPI cards for the student's metrics
- 📊 Column charts for scores
- 📈 Line chart for progress over terms
- 🍩 Donut charts for distribution
- 📋 Detail table
- 🎛️ Slicer for choosing a student

### 💬 Tooltip Page

<p align="center">
<img src="Output/Tooltips.png" alt="Tooltip Page" width="60%">
</p>

A custom tooltip page. Hovering over a chart shows score and attendance KPIs plus a score breakdown by exam type, without leaving the page.

---

## 📌 Key Metrics & Analysis

| Metric / Visual | What it shows |
|---|---|
| 👥 **Total Students** | Number of students in the current selection |
| 📝 **Average Score %** | Average academic performance |
| 📅 **Attendance %** | Average attendance rate |
| 📊 **Score Comparison** | Scores compared across subjects and classes |
| 📈 **Term Trend** | How performance changes from term to term |
| 🍩 **Behavior Distribution** | Share of different behavior types |
| 📋 **Student Table** | Row-level values for each student |

*Interactive selections may change the displayed results.*

---

## 🗃️ Data Model

The report is built from four source files:

| File | Purpose |
|---|---|
| `Students.csv` | Student details such as class and section |
| `Scores.csv` | Subject, term, and exam scores |
| `Attendance.csv` | Attendance records |
| `Behavior.csv` | Behavior records and types |

Tables are connected through relationships, so slicers and chart selections update every visual on the page.

---

## 🎛️ Filters & Interactivity

- 🎛️ **Slicers** on the analysis pages to filter by Class, Section, Subject, and Term.
- 🧭 **Page navigator** to switch between pages.
- 💬 **Custom tooltips** that show extra detail on hover.
- 🖱️ **Cross-filtering:** select a bar, slice, or row to see how other visuals respond.

---

## 🎨 Dashboard Design

- 🔵 Dark navy sidebar and header
- 🟦 Blue chart colours with red and orange accents for highlights
- ⬜ Clean white visual containers on a light background
- 🔢 KPI cards arranged for quick scanning
- 🧭 Consistent layout across all pages

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI** | Dashboard development and data visualization |
| **Power Query** | Data import and cleaning |
| **DAX** | Measures and calculations |
| **CSV Files** | Source data |

---

## ▶️ How to Use

### 💻 Requirements

- Microsoft Power BI Desktop
- `Student_dashboard.pbix`

### 🚀 Steps

1. Open `Student_dashboard.pbix` in Power BI Desktop.
2. Start on **Academic Overview** to review the main KPIs.
3. Use the slicers to filter by Class, Section, Subject, or Term.
4. Open **Behavior & Attendance** to explore behavior and attendance patterns.
5. Open **Student Profile** to look at one student in detail.
6. Hover over charts to see the custom tooltips.
7. Clear or change selections to compare different groups.

---

## 🎥 Project Overview Video

<div align="center">

### ▶️ [Watch the Student Dashboard Project Overview](https://drive.google.com/)

</div>

<!-- Replace the link above with your Google Drive video link. -->

---

## 📁 Project Structure

```text
📦 Student_dashboard
│
├── 📊 Student_dashboard.pbix
├── 📄 README.md
├── 📁 Assets
├── 📁 Dataset
└── 📁 Output
    ├── 1. Academic Overview.png
    ├── 2. Behavior & Attendance.png
    ├── 3. Student Profile.png
    └── Tooltips.png
```

---

## 🧠 Skills Demonstrated

- 📊 Power BI dashboard development
- 🧹 Data cleaning and transformation
- 🧩 Data modeling and relationships
- 🧮 DAX measures
- 🎓 Education and student performance analysis
- 📅 Attendance and behavior analysis
- 💬 Custom tooltip pages
- 🎛️ Slicers and interactive navigation
- 🎨 Dashboard design and layout
- 💡 Communicating insights through visuals

---

## 👨‍💻 Author

<div align="center">

### 🌟 Ayush Donga

**B.Sc IT Student | Aspiring Data Analyst & AI/ML Engineer 🤖**

`📊 Power BI` · `📈 Data Analytics` · `📗 Excel` · `🐍 Python`

**Project File:** `Student_dashboard.pbix`

</div>

---

<div align="center">

### 🎓 Turn student data into meaningful insights. 🚀

**📊 Academics • 📅 Attendance • 🧭 Behavior • 👤 Student Profiles**

</div>
