# 📊 iFood Marketing Campaign Analysis & Customer Response Prediction

## 📌 Project Overview
Marketing campaigns are a key revenue driver for consumer platforms like **iFood**, but untargeted campaigns increase cost and reduce return on investment (ROI).  
This project analyzes customer demographic, behavioral, and transactional data to **identify high-conversion customer segments** and **predict campaign response** using statistical analysis and machine learning.

The goal is to enable **data-driven marketing decisions** by targeting customers who are most likely to respond positively to campaigns.

---

## 🎯 Objectives
- Analyze customer behavior and spending patterns
- Identify high-performing customer segments
- Validate insights using statistical hypothesis testing
- Build predictive models to estimate campaign response
- Provide actionable business recommendations to improve ROI

---

## 📂 Dataset Description
- **Dataset:** iFood Marketing Campaign Dataset  
- **Records:** 2,205 customers  
- **Features:** 39 variables  
- **Target Variable:** `Response`  
  - `1` → Customer accepted the campaign  
  - `0` → Customer did not accept the campaign  

### Feature Categories
- **Demographics:** Income, Age, Marital Status (one-hot encoded), Education (one-hot encoded)
- **Household Information:** Kidhome, Teenhome
- **Customer Behavior:** Recency, Customer_Days
- **Spending Behavior:** Product-wise spending and total spend
- **Campaign History:** Previous campaign acceptance indicators

---

## 🛠 Tools & Technologies
- **Programming Language:** Python  
- **Libraries:** pandas, NumPy, matplotlib, seaborn  
- **Statistics:** scipy (chi-square test, t-test)  
- **Machine Learning:** scikit-learn  
- **Models Used:** Logistic Regression, Random Forest  

---

## 🔍 Exploratory Data Analysis (EDA)
Key EDA steps included:
- Distribution of campaign responses
- Income vs response comparison
- Total spending vs response analysis
- Segment-wise conversion analysis by marital status and education

### Key Observation
- **Overall campaign conversion rate:** **15.10%**
- Responders tend to have **higher income and higher total spending**

---

## 📊 Business KPIs
- Campaign Conversion Rate
- Segment-wise Conversion Rate (Marital Status, Education)
- Average Income per Segment
- Average Total Spending per Segment

These KPIs help estimate **return-on-investment potential** for different customer groups.

---

## 🧪 Statistical Hypothesis Testing

### 1️⃣ Marital Status vs Campaign Response
- **Test:** Chi-square test  
- **p-value:** 2.5 × 10⁻⁷  

**Result:**  
Marital status has a **statistically significant impact** on campaign response.

---

### 2️⃣ Income vs Campaign Response
- **Test:** Independent t-test  
- **p-value:** 4.18 × 10⁻¹³  

**Result:**  
Customers who responded to campaigns have **significantly higher income** than non-responders.

---

## 🤖 Predictive Modeling

Two classification models were trained and evaluated:

### Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|------|----------|-----------|--------|----------|---------|
| Logistic Regression | 0.88 | 0.64 | 0.43 | 0.52 | **0.91** |
| Random Forest | 0.88 | 0.85 | 0.25 | 0.39 | 0.87 |

- **Logistic Regression** achieved the best ROC-AUC, making it suitable for ranking high-probability responders.
- **Random Forest** was used for feature importance analysis.

---

## ⭐ Feature Importance (Top Drivers)
Key factors influencing campaign response:
1. Customer_Days (customer tenure)
2. Recency (recent activity)
3. AcceptedCmpOverall (previous campaign acceptance)
4. TotalSpend
5. Income

These indicate that **engagement history and spending behavior** are the strongest predictors of response.

---

## 📋 Segment-Level Summary (Final Output)
A consolidated summary table was created combining:
- Marital Status
- Education Level
- Total Customers
- Responders
- Conversion Rate
- Average Income
- Average Total Spend

### Top Performing Segments
- **Widow and Single** marital groups show the highest conversion rates
- **PhD and Master’s educated customers** demonstrate stronger responsiveness
- High-spending segments consistently indicate better ROI potential

---

## 📌 Business Insights
- Higher income and higher historical spending strongly correlate with campaign response
- Customers who accepted previous campaigns are more likely to respond again
- Recently active customers have higher conversion probability
- Targeting quality segments is more effective than mass outreach

---

## ✅ Business Recommendations
- Prioritize campaigns for **high-spending and recently active customers**
- Use **previous campaign acceptance** as a primary targeting filter
- Focus marketing efforts on **high-conversion demographic segments**
- Reduce marketing costs by excluding low-probability customers using predictive models

---

## 📄 Conclusion
This project demonstrates how combining exploratory data analysis, statistical validation, and machine learning can significantly improve marketing campaign effectiveness.  
By identifying high-value customer segments and predicting campaign response, businesses can **optimize marketing spend, increase conversion rates, and maximize ROI** through targeted outreach strategies.

---

## 🧾 Resume-Ready Highlights
- Analyzed marketing campaign data to identify high-conversion customer segments using statistical analysis and machine learning.
- Applied chi-square and t-tests to validate the impact of demographic and behavioral factors on campaign response.
- Built predictive models achieving **~0.91 ROC-AUC** to support data-driven marketing targeting decisions.

---

## 📁 Repository Structure
📦 iFood-Marketing-Analytics
┣ 📄 README.md
┣ 📓 marketing_campaign_analysis.ipynb
┣ 📊 campaign_segment_summary.csv
┗ 📁 data
┗ ifood_df.csv