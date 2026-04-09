# 📊 Student Performance Analysis

## 🎯 Project Overview
This project analyzes student academic performance using Python, SQL (SQLite), and data visualization techniques. The goal is to identify key factors that influence student success and failure, such as study hours, attendance, and previous academic performance.

The project simulates a real-world data analysis workflow used by data analysts to extract insights and support decision-making.

---

## ❗ Problem Statement
Student performance varies due to multiple academic and behavioral factors. Understanding what influences grades can help educators identify at-risk students and improve learning outcomes.

This project aims to answer:
- What factors most affect student performance?
- How do study habits impact final grades?
- Which students are at risk of failing?

---

## 🛠 Tools & Technologies Used
- Python (Pandas, Matplotlib, Seaborn)
- SQLite (SQL queries inside Python)
- Jupyter Notebook
- Data Visualization Libraries
- Git & GitHub

---

## 📁 Project Structure
student-performance-analysis/
│
├── data/
│   └── student_analysis_performance.csv
│
├── database/
│   └── students.db
│
├── notebooks/
│   └──student_analysis_peroformance.ipynb
│
├── sql/
│   └── queries.sql
│
├── visuals/
│   ├── studyHours_vs_FinalGrade.png
│   ├── FinalGrade_vs_Attendance.png
│   └── subject_By_mean.png
│
└── README.md

---

## 📊 Data Description
The dataset contains the following features:

- StudentID: Unique identifier for each student
- Gender: Male / Female
- StudyHours: Number of hours studied
- Attendance: Attendance percentage
- PreviousGrade: Previous academic performance
- FinalGrade: Final exam score
- Subject: Subject category (Math, Science, English)

---

## 🔍 Key Insights

- Students who study less than 2 hours consistently score below 50%, indicating high risk of failure.
- Study hours have the strongest positive impact on final grades.
- Attendance shows a moderate relationship with performance but is not sufficient alone.
- Previous academic performance is the best predictor of final grades.
- Science shows the highest average performance, while English shows the lowest.

---

## 📈 Visualizations

### Study Hours vs Final Grade
This graph shows a strong positive correlation between study time and academic performance.

![Study Hours](visuals/study_hours.png)

---

### Attendance vs Final Grade
Attendance has a weaker correlation compared to study hours.

![Attendance](visuals/attendance.png)

---

### Subject Performance Comparison
Science students perform slightly better on average compared to other subjects.

![Subject Performance](visuals/subject_performance.png)

---

## 🧠 SQL Analysis Examples

### Average Grade by Subject
```sql
SELECT Subject, AVG(FinalGrade) AS avg_grade
FROM students
GROUP BY Subject
ORDER BY avg_grade DESC;
```


💡 Future Improvements
Add Power BI dashboard for interactive visualization
Expand dataset with more students and subjects
Build predictive model using machine learning
Add student performance prediction system

👨‍💻 Author

Cyber_Emperor
Computer Science Student | Data Analytics Enthusiast

⭐ Final Note

This project demonstrates foundational data analysis skills including data cleaning, exploratory data analysis, SQL querying, and visualization. It serves as a stepping stone toward more advanced data science and machine learning projects.