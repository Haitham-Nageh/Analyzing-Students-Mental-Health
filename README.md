# Students' Mental Health Analysis 🧠📊

## 📊 Project Overview
This project explores whether studying at a university in a different country affects students’ mental health.

Using a dataset from a **Japanese international university (2018 study)**, we analyze relationships between:
- Depression levels
- Social connectedness
- Acculturative stress
- Length of stay in a foreign country

The goal is to investigate whether international students face higher mental health risks and whether time spent abroad influences these outcomes.

---

## 📁 Dataset
The dataset used in this project is:

`students`

It contains survey data from students, including international and domestic groups.

| Field | Description |
|------|-------------|
| inter_dom | Student type (International / Domestic) |
| japanese_cate | Japanese language proficiency |
| english_cate | English language proficiency |
| academic | Academic level (Undergraduate / Graduate) |
| age | Age of student |
| stay | Length of stay in years |
| todep | Depression score (PHQ-9) |
| tosc | Social connectedness score (SCS) |
| toas | Acculturative stress score (ASISS) |

---

## 🧹 Data Analysis Approach
The analysis was performed using **PostgreSQL**.

Key steps:
- Filtered dataset for international students
- Grouped data by length of stay (`stay`)
- Calculated summary statistics for each group

---

## 📊 Key Query Used

The main SQL query used in this project:

```sql
SELECT stay,
    COUNT(*) AS count_int,
    ROUND(AVG(todep),2) AS average_phq,
    ROUND(AVG(tosc),2) AS average_scs,
    ROUND(AVG(toas),2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC;
```
## 📈 Metrics Analyzed

For international students, we calculated:
- Average depression score (PHQ-9)
- Average social connectedness (SCS)
- Average acculturative stress (ASISS)
- Number of students per stay duration
  
## 🎯 Key Insights
- International students may experience higher psychological stress
- Longer stay can influence mental health indicators
- Social connectedness tends to vary with adaptation over time
- Acculturative stress is an important predictor of mental well-being
  
## 🛠️ Tools Used
- SQL (PostgreSQL)
- DataCamp DataLab
- Data Analysis & Aggregation Techniques
  
##👤 Author
- Students' Mental Health Data Analysis Project
- Focus: International student well-being & statistical insights
