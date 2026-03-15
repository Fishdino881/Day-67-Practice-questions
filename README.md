# Day-67-Practice-questions

###  Overview

Practice questions help reinforce concepts learned in **data engineering, SQL, Python, and cloud computing**.
Solving problems improves **problem-solving skills and practical understanding**.

---

##  SQL Practice Questions

**1️ Find the total number of employees in a table**

```sql
SELECT COUNT(*) FROM employees;
```

**2 Find employees with salary greater than 50,000**

```sql
SELECT name, salary
FROM employees
WHERE salary > 50000;
```

**3️ Find average salary by department**

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

---

##  Python / Pandas Practice

**1️ Load a CSV file**

```python
import pandas as pd

data = pd.read_csv("data.csv")
print(data.head())
```

**2️ Remove missing values**

```python
data = data.dropna()
```

**3️ Calculate average value**

```python
data["sales"].mean()
```

---

##  Data Engineering Questions

**Q1:** What does ETL stand for?
**Answer:** Extract, Transform, Load.

**Q2:** What is a data warehouse?
**Answer:** A system used to store and analyze large structured datasets.

**Q3:** What tool is commonly used for distributed data processing?
**Answer:** Apache Spark.

---

