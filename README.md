# DecodeLabs Data Analytics Internship Portfolio 🚀

Welcome to my data analytics repository! This portfolio documents my progress, code, and deliverables during my internship with DecodeLabs. It is structured week-by-week, showcasing transition from raw, messy data into actionable business intelligence.

---

## 📂 Repository Structure

* **`Week 1/`** - Data cleaning fundamentals, basic structural setups, and initial raw data handling.
* **`Week 2/`** - Exploratory Data Analysis (EDA), descriptive statistics, outlier identification, and visualization.

---

## 📈 Featured Project: Week 2 Exploratory Data Analysis (EDA)

In Week 2, I performed a complete EDA cycle on an e-commerce sales dataset. This process followed the **Input-Process-Output (IPO)** analytical framework.

### 1. Key Performance Indicators (KPIs)
* **Total Transactions Analyzed**: 1,200 orders
* **Gross Revenue**: $1,255,862.96
* **Net Revenue (Shipped & Delivered)**: $485,507.90

### 2. Visualization: Gross Revenue by Product Category
Below is the publication-grade visualization generated using `matplotlib` and `seaborn` showing our primary revenue drivers:

![Gross Revenue Breakdown](Week%202/Gross_Revenue_Breakdown.png)

### 3. Core Insights & Trends
* **Top Revenue Generator**: **Chairs** generated the highest total gross revenue at **$195,620.11**, followed closely by **Printers** at **$194,424.61**.
* **Highest Sales Volume**: **Printers** led in unit sales with **181 units sold**.
* **Lowest Performer**: **Phones** generated the least revenue overall, bringing in **$147,774.39** across 156 transactions.

### 4. Descriptive Statistics & Outliers
* **Average Order Quantity**: 2.94 items (Median: 3.0 items)
* **Average Transaction Value**: $1,046.55
* **Outlier Analysis**: Standard Interquartile Range (IQR) analysis on order quantities returned **0 outliers**, proving that order sizes are highly consistent across all products (ranging strictly from 1 to 5 items).

---

## 🛠️ Tech Stack & Skills Highlighted
* **Languages**: Python (Pandas, NumPy, Matplotlib, Seaborn)
* **Tools**: Jupyter Notebook, VS Code, Git/GitHub
* **Analytical Skills**: Descriptive Statistics, Outlier Detection (IQR), Data Wrangling, Visual Storytelling