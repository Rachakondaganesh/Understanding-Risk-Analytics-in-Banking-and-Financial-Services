# 🏦 Understanding Risk Analytics in Banking and Financial Services Project

This project explores a **Banking Dataset** using **Python** and **MySQL** to analyze customer attributes, income distribution, and demographic trends.
The main goal is to derive actionable insights for risk assessment, customer segmentation, and loyalty classification using **EDA (Exploratory Data Analysis)** techniques.

---

## 📘 Overview

The dataset, stored in a **MySQL database**, contains customer-level information such as:

* Estimated income
* Nationality and occupation
* Credit card ownership
* Fee structure and risk weighting
* Loyalty classification and property ownership

This project connects to the database using **PyMySQL**, performs data extraction, cleaning, transformation, and visualization.

---

## 🧩 Project Objectives

* Extract data directly from **MySQL** using Python
* Perform **data cleaning and exploratory analysis**
* Analyze **income bands** and categorize customers by earnings
* Study **gender-based distributions** across multiple categorical variables
* Understand customer trends to aid in **risk and loyalty assessment**

---

## 🧠 Key Insights from Python Analysis

* ✅ Dataset was **clean** with no missing values
* 💵 Income distribution categorized into:

  * **Low**: below $100,000
  * **Medium**: $100,000 – $300,000
  * **High**: above $300,000
* 📊 Majority of customers fall within the **medium-income band**
* 👨‍💼 **Gender-based distribution** varies across occupation, nationality, and risk-weighting
* 🧾 Created **bar charts** for visual comparisons across key features like:

  * Occupation vs. Gender
  * Fee Structure vs. Gender
  * Risk Weighting vs. Gender
  * Loyalty Classification vs. Gender

---

## ⚙️ Tools & Technologies

| Tool                       | Purpose                                      |
| -------------------------- | -------------------------------------------- |
| **Python (Pandas, NumPy)** | Data extraction and manipulation             |
| **PyMySQL**                | MySQL database connection and data retrieval |
| **Matplotlib & Seaborn**   | Visualization and trend analysis             |
| **MySQL**                  | Data storage and management                  |
| **PyCharm**                | Development environment                      |

---

## 📊 Analysis Performed

### 🔹 1. Data Extraction

* Connected to the **bank_data** database using PyMySQL
* Retrieved all records from the `customer` table
* Loaded the result into a Pandas DataFrame

### 🔹 2. Data Cleaning

* Verified the dataset had **no missing or duplicate values**
* Confirmed **column data types** using `.info()`
* Performed basic **descriptive statistics** with `.describe()`

### 🔹 3. Income Categorization

Used income bins to classify customers:

```python
bins = [0, 100000, 300000, float('inf')]
labels = ['low', 'med', 'high']
df['Income Band'] = pd.cut(df['Estimated Income'], bins=bins, labels=labels, right=False)
```

Visualized with:

```python
df['Income Band'].value_counts().plot(kind='bar')
```

### 🔹 4. Exploratory Data Analysis

Created countplots to visualize relationships between **categorical columns** and **gender**, e.g.:

```python
sns.countplot(data=df, x='Occupation', hue='GenderId')
```

---

## 📂 Project Structure

```
Banking_Data_Analysis/
│
├── bank_analysis.py               # Main Python script for analysis
├── banking_schema.sql             # MySQL database schema (optional)
├── README.md                      # Project documentation
└── images/                        # (Optional) EDA visualizations and plots
```

---

## 🚀 How to Run

### 🔹 Prerequisites

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn pymysql
```

### 🔹 Steps to Execute

1. Ensure your MySQL database (`bank_data`) and table (`customer`) are available
2. Update your database credentials in the script:

   ```python
   connect = pymysql.connect(host="localhost", user="root", password="yourpassword", db="bank_data")
   ```
3. Run the script:

   ```bash
   python bank_analysis.py
   ```
4. Visualizations will display automatically in pop-up windows.

---

## 📈 Future Enhancements

* Integrate **Power BI** or **Tableau** for dashboard visualization
* Apply **clustering algorithms** for customer segmentation
* Perform **risk scoring** using statistical modeling or machine learning
* Analyze **credit card usage** and **income correlation**

---

## 👤 Author

**Rachakonda Ganesh**
📧 [[rachakondaganesh60@gmail.com](mailto:rachakondaganesh60@gmail.com)]
🔗 [GitHub](https://github.com/Rachakondaganesh)
🔗 [LinkedIn](https://www.linkedin.com/in/rachakonda-ganesh-2782452a8)

---

## 🏁 Conclusion

This project demonstrates how to connect **Python and MySQL** to perform end-to-end **data extraction, cleaning, and exploratory analysis**.
It provides valuable insights into **customer income distribution**, **gender patterns**, and **risk classification** — crucial for **banking and financial decision-making**.
