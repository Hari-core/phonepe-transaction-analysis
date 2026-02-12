# 📊 PhonePe Digital Transactions – Advanced Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

## 📌 Project Overview

This project performs an end-to-end exploratory and analytical study of PhonePe transaction data across Indian states and districts.

The objective was to uncover:

- 📈 Transaction growth trends
- 💳 Dominant transaction categories
- 📱 Device brand adoption patterns
- 👥 Digital penetration vs population
- 🏙️ Demographic impact on transaction behavior
- 💰 User spending intensity across states

The analysis provides both **descriptive insights** and **correlation-based findings** to understand India’s digital payments ecosystem.

---

## 🧰 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 📂 Dataset Structure

The project integrates multiple datasets:

| Dataset | Description |
|----------|-------------|
| State Transactions & Users | State-wise transactions, amount, ATV, users, app opens |
| Transaction Type Split | State-wise split by transaction category |
| State Device Data | Brand-wise registered users |
| District Transactions | District-level transaction metrics |
| District Demographics | Population, area, and density |

---

# 🔎 Analysis Breakdown

---

## 1️⃣ Transaction Growth Analysis

- Consistent growth from 2018 to 2021
- Significant acceleration post-2020
- Transaction amount grows proportionally with volume

📌 **Insight:** Digital adoption experienced structural growth post-2020.

---

## 2️⃣ Transaction Type Distribution

Latest quarter analysis shows:

- 🛍️ Merchant payments dominate
- 🤝 Peer-to-peer payments closely follow
- 🔌 Recharge & bill payments moderate share
- 💼 Financial services minimal share

📌 **Insight:** Merchant ecosystem is the backbone of digital payments.

---

## 3️⃣ Users to Population Ratio

Calculated as:

```
Registered Users / Total Population
```

Key Findings:

- Delhi, Telangana, Karnataka show high digital penetration
- Some states still show moderate adoption levels

📌 **Insight:** Digital adoption is uneven across geography.

---

## 4️⃣ Population Density vs Transaction Volume

Correlation calculated using:

```python
district_merged['Density'].corr(district_merged['Transactions'])
```

Result:
```
≈ 0.30 (Moderate Positive Correlation)
```

📌 **Insight:** Higher density regions tend to generate more transactions.

---

## 5️⃣ Average Transaction Amount per User

Calculated:

```
Total Transaction Amount / Total Registered Users
```

Top States:
- Telangana
- Karnataka
- Andhra Pradesh

Bottom States:
- Lakshadweep
- Tripura
- Kerala

📌 **Insight:** Some states have fewer users but higher per-user intensity.

---

## 6️⃣ Device Brand Usage Analysis

Findings:

- Xiaomi & Samsung dominate
- Vivo & Oppo strong mid-tier presence
- Apple niche but urban concentrated

📌 **Insight:** Affordable Android devices drive digital inclusion.

---

# 📊 Visualizations

## 📈 Transaction Trend Over Time

![Transaction Trend](images/transaction_trend_karnataka.png)

---

## 🥧 Transaction Type Distribution

![Transaction Type Pie](images/transaction_type_pie.png)

---

## 🏙️ Population Density Distribution

![District Density](images/district_density_maharashtra.png)

---

## 📱 Device Brand Usage Ratio

![Device Usage](images/device_usage_maharashtra.png)

---

# 🧠 Key Business Insights

- Digital payment growth is strongly urban-driven
- Merchant transactions form the core digital economy
- Population density moderately influences transaction volume
- Android ecosystem plays a crucial role in adoption
- Significant untapped potential exists in lower-penetration states

---

# 📁 Repository Structure

```
phonepe-digital-analysis/
│
├── projectphonepe.ipynb
├── README.md
├── district_code_mapping.csv
├── images/
│   ├── transaction_trend_karnataka.png
│   ├── transaction_type_pie.png
│   ├── district_density_maharashtra.png
│   └── device_usage_maharashtra.png
```

---

# 🎯 Conclusion

This project demonstrates:

- Advanced data cleaning & transformation
- Multi-dataset merging
- Correlation analysis
- Business interpretation of data
- Visualization-driven storytelling

It reflects practical skills required for real-world Data Analyst roles.

---

## 👨‍💻 Author

**Harikrishnan H**  
Data Analyst | SQL | Python | Power BI  

---

⭐ If you found this project insightful, consider giving it a star!
