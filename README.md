# 👥 HR Attrition Analysis

A Python-based **HR Attrition Analysis** project that analyzes employee demographics, income, job roles, departments, overtime, job satisfaction, work-life balance, and years at the company to identify factors associated with employee attrition.

The project uses **Pandas, NumPy, Matplotlib, and Seaborn** to perform exploratory data analysis (EDA), generate visualizations, calculate attrition rates, and extract important HR insights.

---

## 🚀 Project Overview

Employee attrition is an important challenge for organizations because high employee turnover can increase recruitment costs, reduce productivity, and affect team performance.

This project analyzes an HR dataset containing **1,000 employee records** to understand:

* Overall employee attrition
* Attrition across departments
* Attrition by job role
* Attrition by gender
* Impact of overtime
* Employee age distribution
* Monthly income distribution
* Years at the company
* Job satisfaction
* Work-life balance
* Income differences between employees who left and stayed

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Microsoft Excel** – Dataset and report storage

---

## 📂 Project Structure

```text
HR-Attrition-Analysis/
│
├── hr_attrition_dataset.xlsx
├── hr_attrition_analysis.py
├── HR_Attrition_Report.xlsx
└── README.md
```

---

## 📋 Dataset

The dataset contains **1,000 employee records** and **10 columns**.

### Dataset Columns

| Column            | Description                                |
| ----------------- | ------------------------------------------ |
| `Age`             | Employee age                               |
| `Attrition`       | Whether the employee left the organization |
| `Department`      | Employee's department                      |
| `Gender`          | Employee gender                            |
| `JobRole`         | Employee's job role                        |
| `MonthlyIncome`   | Employee's monthly income                  |
| `OverTime`        | Whether the employee works overtime        |
| `YearsAtCompany`  | Number of years at the company             |
| `JobSatisfaction` | Employee job satisfaction score            |
| `WorkLifeBalance` | Employee work-life balance score           |

### Dataset Size

```text
Rows: 1,000
Columns: 10
```

---

# 🔄 Analysis Performed

## 1. Attrition Distribution

A count plot is used to compare employees who stayed with the organization against employees who left.

```python
sns.countplot(
    x='Attrition',
    data=df
)
```

---

## 2. Employee Age Distribution

A histogram is used to understand the distribution of employee ages.

```python
plt.hist(
    df['Age'],
    bins=15
)
```

---

## 3. Monthly Income Distribution

The project analyzes employee salary distribution using a histogram.

```python
plt.hist(
    df['MonthlyIncome'],
    bins=20
)
```

---

## 4. Attrition by Department

Attrition is compared across:

* HR
* Research & Development
* Sales

```python
sns.countplot(
    x='Department',
    hue='Attrition',
    data=df
)
```

---

## 5. Attrition by Job Role

The project analyzes attrition across different job roles:

* Developer
* HR Executive
* Manager
* Research Scientist
* Sales Executive

---

## 6. Attrition by Gender

A comparison is performed to identify differences in attrition between male and female employees.

---

## 7. Attrition by Overtime

Overtime is analyzed to understand its relationship with employee attrition.

---

## 8. Crosstab Analysis

Department and job-role attrition counts are calculated using Pandas `crosstab()`.

```python
pd.crosstab(
    df['Department'],
    df['Attrition']
)
```

This provides a detailed numerical comparison of employees who stayed and left.

---

## 9. Correlation Analysis

A correlation heatmap is created using:

* Age
* Monthly Income
* Years at Company
* Job Satisfaction
* Work-Life Balance

```python
numeric_cols = [
    'Age',
    'MonthlyIncome',
    'YearsAtCompany',
    'JobSatisfaction',
    'WorkLifeBalance'
]

sns.heatmap(
    df[numeric_cols].corr(),
    annot=True,
    cmap='coolwarm'
)
```

---

## 10. Age vs Attrition

A box plot compares employee age between employees who stayed and employees who left.

---

## 11. Income vs Attrition

A box plot is used to compare monthly income between employees who stayed and employees who left.

---

## 12. Years at Company vs Attrition

The project compares employee tenure between the two attrition groups.

---

# 📊 Key Results

## HR Summary

| Metric                    |    Result |
| ------------------------- | --------: |
| Total Employees           |     1,000 |
| Attrition Rate            |     50.4% |
| Employees Who Left        |       504 |
| Employees Who Stayed      |       496 |
| Average Age               |     40.58 |
| Average Monthly Income    | 66,724.96 |
| Average Years at Company  |      9.85 |
| Average Job Satisfaction  |      2.46 |
| Average Work-Life Balance |      2.45 |

---

# 📈 Department-wise Attrition

| Department             | Stayed | Left |
| ---------------------- | -----: | ---: |
| HR                     |    164 |  158 |
| Research & Development |    161 |  167 |
| Sales                  |    171 |  179 |

### Key Observation

**Sales** recorded the highest number of employees leaving, with **179 attrition cases**.

---

# 💼 Job Role-wise Attrition

| Job Role           | Stayed | Left |
| ------------------ | -----: | ---: |
| Developer          |     96 |  103 |
| HR Executive       |     96 |   94 |
| Manager            |     96 |  119 |
| Research Scientist |    123 |   86 |
| Sales Executive    |     85 |  102 |

### Key Observation

**Manager** recorded the highest number of attrition cases with **119 employees leaving**.

---

# 💰 Income Analysis

Average income of employees who left:

```text
66,042.08
```

Average income of employees who stayed:

```text
67,418.85
```

The difference suggests that average income was slightly higher among employees who stayed compared with employees who left.

---

# 📊 Attrition Rate

The overall attrition rate is:

```text
50.4%
```

Distribution:

```text
Employees Who Left:  50.4%
Employees Who Stayed: 49.6%
```

This indicates a relatively high level of employee turnover in the analyzed dataset.

---

# 💡 Key HR Insights

Based on the analysis:

* The overall employee attrition rate is **50.4%**.
* **Sales** has the highest number of employees who left.
* **Managers** have the highest number of attrition cases among the analyzed job roles.
* Employees who stayed have a slightly higher average monthly income than employees who left.
* Attrition should be monitored alongside **overtime, job satisfaction, work-life balance, and tenure**.
* The relatively high attrition rate suggests that employee retention could be an important area for HR intervention.

---

# 📊 Visualizations Generated

The project creates the following visualizations:

1. 📊 Employee Attrition Distribution
2. 👥 Employee Age Distribution
3. 💰 Monthly Income Distribution
4. 🏢 Attrition by Department
5. 💼 Attrition by Job Role
6. ⚧️ Attrition by Gender
7. ⏰ Attrition by Overtime
8. 🔥 Correlation Heatmap
9. 📦 Age vs Attrition
10. 💵 Income vs Attrition
11. 📅 Years at Company vs Attrition

---

# ▶️ How to Run the Project

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/HR-Attrition-Analysis.git
```

## 2. Navigate to the Project

```bash
cd HR-Attrition-Analysis
```

## 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

## 4. Run the Python Script

```bash
python hr_attrition_analysis.py
```

The program will:

* Load the Excel dataset
* Display dataset information
* Perform descriptive statistics
* Analyze employee attrition
* Generate visualizations
* Perform department and job-role analysis
* Calculate attrition rates
* Compare income between attrition groups
* Identify key HR insights
* Generate an Excel report

---

# 📁 Output Report

After execution, the project generates:

```text
HR_Attrition_Report.xlsx
```

The report contains the analyzed employee dataset and can be used for further HR analysis or dashboard development.

---

# 🔮 Future Improvements

This project can be further enhanced by:

* Building an interactive **Power BI HR Dashboard**
* Creating a **Streamlit HR Analytics Dashboard**
* Adding employee attrition prediction using Machine Learning
* Using Logistic Regression or Random Forest for prediction
* Creating an employee risk score
* Performing feature importance analysis
* Adding department-level attrition percentages
* Adding interactive filters
* Creating automated HR reports
* Developing an employee retention recommendation system

---

# 🎯 Learning Outcomes

This project helped practice:

* Exploratory Data Analysis (EDA)
* Pandas DataFrame operations
* NumPy numerical analysis
* Data visualization
* Statistical analysis
* Crosstab analysis
* Correlation analysis
* HR analytics
* Business insight generation
* Excel report generation
* Python-based data storytelling

---

# 👨‍💻 Author

**Saksham Srivastava**

**BCA Student | Data Analyst | Frontend Developer**

---

## ⭐ Support

If you found this project useful, consider giving the repository a **⭐ Star** on GitHub.
