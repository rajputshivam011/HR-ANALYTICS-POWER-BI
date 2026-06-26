# 👥 HR Analytics Dashboard | Power BI

## 📌 Project Overview

This project presents an interactive **HR Analytics Dashboard** built in **Microsoft Power BI** to analyze employee attrition, workforce demographics, salary distribution, job roles, and employee engagement metrics.

The dashboard helps HR professionals, managers, and business leaders identify attrition patterns, understand workforce trends, and make data-driven decisions to improve employee retention and organizational performance.

---

## 🎯 Business Objective

The primary objective of this dashboard is to:

* Monitor employee attrition trends.
* Identify key drivers of employee turnover.
* Analyze attrition across departments, education fields, age groups, and salary bands.
* Understand workforce demographics.
* Support strategic workforce planning.
* Improve employee retention through data-driven HR decisions.

---

## 📊 Executive KPI Summary

The dashboard provides a snapshot of key HR metrics:

| KPI             | Value      |
| --------------- | ---------- |
| Total Employees | 1,470      |
| Total Attrition | 237        |
| Attrition Rate  | 16%        |
| Average Age     | 37 Years   |
| Average Salary  | 6.50K      |
| Average Tenure  | 7.01 Years |

### Gender Distribution (Attrition)

| Gender | Count |
| ------ | ----- |
| Male   | 82    |
| Female | 53    |

---

## 📈 Key Dashboard Insights

### 1. Attrition by Education Field

Employee attrition is analyzed based on educational background.

| Education Field  | Attrition % |
| ---------------- | ----------- |
| Life Sciences    | 37.55%      |
| Medical          | 26.58%      |
| Marketing        | 14.77%      |
| Technical Degree | 13.50%      |
| Other            | 4.64%       |

### Key Insight

* Employees from **Life Sciences** contribute the highest attrition.
* Medical and Marketing fields also show notable turnover rates.

---

### 2. Attrition by Age Group

Understanding employee exits by age category.

| Age Group | Attrition Count |
| --------- | --------------- |
| 18–25     | 44              |
| 26–35     | 116             |
| 36–45     | 43              |
| 46–55     | 26              |
| 55+       | 8               |

### Key Insight

* Employees aged **26–35** account for nearly half of total attrition.
* Early-career professionals show the highest turnover risk.

---

### 3. Attrition by Salary Band

Salary-based attrition analysis highlights compensation-related trends.

| Salary Band | Attrition |
| ----------- | --------- |
| Up to 5K    | 163       |
| 5K–10K      | 49        |
| 10K–15K     | 20        |
| 15K+        | 5         |

### Key Insight

* Employees in lower salary brackets exhibit significantly higher attrition.
* Compensation and career growth opportunities may influence retention.

---

### 4. Attrition by Job Role

Analysis of employee turnover across different job functions.

| Job Role               | Attrition |
| ---------------------- | --------- |
| Sales Executive        | 57        |
| Research Scientist     | 47        |
| Sales Representative   | 33        |
| Manufacturing Director | 10        |
| Research Director      | 2         |

### Key Insight

* Sales-related roles experience the highest attrition.
* Retention initiatives should focus on customer-facing positions.

---

### 5. Attrition by Years at Company

Employee exits based on tenure.

### Key Insight

* Attrition peaks during the initial years of employment.
* Retention programs should target employees within their first few years at the organization.

---

## 🏢 Workforce Analysis

The dashboard enables HR teams to analyze:

* Employee demographics
* Department-wise turnover
* Education background
* Job role distribution
* Compensation impact on attrition
* Employee tenure patterns

---

## 🎛️ Interactive Dashboard Features

### Dynamic Filters

Users can analyze attrition data by:

* Human Resources
* Life Sciences
* Marketing
* Medical
* Technical Departments
* Other Educational Fields

These filters allow detailed workforce segmentation and root-cause analysis.

---

## 🛠️ Tools & Technologies Used

| Tool                  | Purpose                        |
| --------------------- | ------------------------------ |
| Power BI Desktop      | Dashboard Development          |
| Power Query           | Data Cleaning & Transformation |
| DAX                   | KPI Calculations               |
| Excel/CSV Dataset     | Data Source                    |
| HR Analytics Concepts | Workforce Analysis             |

---

## 📂 Dataset Overview

The dataset contains employee-level information such as:

* Employee ID
* Age
* Gender
* Department
* Job Role
* Education Field
* Salary
* Years at Company
* Attrition Status
* Job Satisfaction
* Work-Life Balance
* Performance Rating

---

## 📐 DAX Measures Used

### Total Employees

```DAX
Total Employees = COUNT(Employee[EmployeeID])
```

### Total Attrition

```DAX
Total Attrition =
CALCULATE(
    COUNT(Employee[EmployeeID]),
    Employee[Attrition] = "Yes"
)
```

### Attrition Rate %

```DAX
Attrition Rate % =
DIVIDE(
    [Total Attrition],
    [Total Employees],
    0
) * 100
```

### Average Salary

```DAX
Average Salary =
AVERAGE(Employee[MonthlyIncome])
```

### Average Age

```DAX
Average Age =
AVERAGE(Employee[Age])
```

---

## 📷 Dashboard Preview

![HR Analytics Dashboard](PBIP-12.png)

---

## 🔍 Business Findings

### High Attrition Risk Areas

* Employees aged 26–35
* Sales Executives
* Sales Representatives
* Lower salary bands (Up to 5K)

### Positive Indicators

* Senior employees show better retention.
* Higher salary bands have significantly lower attrition rates.

### HR Focus Areas

* Employee engagement programs
* Career progression planning
* Compensation benchmarking
* Training and development initiatives

---

## 💡 Recommendations

### Improve Employee Retention

* Conduct stay interviews with high-risk employees.
* Develop career advancement pathways.
* Enhance onboarding and mentoring programs.

### Compensation Strategy

* Review salary structures for lower-income employees.
* Introduce performance-based incentives.

### Employee Engagement

* Strengthen work-life balance initiatives.
* Improve recognition and reward programs.
* Increase learning and development opportunities.

### Workforce Planning

* Focus retention efforts on employees within their first 3 years.
* Monitor turnover trends in Sales and Research functions.

---

## 🚀 Future Enhancements

* Predictive Attrition Modeling using Machine Learning.
* Employee Sentiment Analysis.
* Diversity & Inclusion Metrics.
* Recruitment Funnel Analytics.
* Workforce Forecasting Dashboard.
* Real-Time HR Monitoring.

---

## 📁 Repository Structure

```text
HR-Analytics-Dashboard/
│
├── Dataset/
│   └── HR_Analytics_Data.xlsx
│
├── Dashboard/
│   └── HR_Analytics_Dashboard.pbix
│
├── Images/
│   └── Dashboard_Screenshot.png
│
├── README.md
│
└── LICENSE
```

---

## 👨‍💻 Author

**Shivam Kr. Rajput**

Data Analyst | Power BI Developer | SQL | Python | Excel | Manufacturing & Business Analytics

### Connect With Me

* LinkedIn: [www.linkedin.com/in/shivamkrrajput](http://www.linkedin.com/in/shivamkrrajput)
* GitHub: https://github.com/rajputshivam011

---

## ⭐ Project Impact

This dashboard demonstrates how HR data can be transformed into actionable business insights using Power BI. By identifying attrition trends, workforce risks, and retention opportunities, organizations can make informed HR decisions that improve employee satisfaction, reduce turnover, and strengthen overall business performance.

**If you found this project helpful, consider giving it a ⭐ Star on GitHub!**
