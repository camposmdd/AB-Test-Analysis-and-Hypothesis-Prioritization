# Data-Driven Business Decisions  

This project aims to **prioritize growth hypotheses** and **analyze the results of an A/B test** to support strategic, data-driven business decisions.  

---

## 📊 Data Description  

The data used in this project comes from the following tables (included in the project folder):  

### 🔹 Table `Hypotheses` — growth hypotheses  
- `Reach` — estimated user reach (scale of 1 to 10)  
- `Impact` — expected impact on users (scale of 1 to 10)  
- `Confidence` — confidence level in the hypothesis (scale of 1 to 10)  
- `Effort` — resources required to test the hypothesis (scale of 1 to 10; the higher the value, the more effort required)  

### 🔹 Table `orders_us` — orders placed  
- `transactionId` — unique order identifier  
- `visitorId` — identifier of the user who placed the order  
- `date` — order date  
- `revenue` — order value  
- `group` — A/B test group the user belongs to  

### 🔹 Table `visits` — recorded visits  
- `date` — date  
- `group` — A/B test group  
- `visits` — number of visits on the specified date for the respective group  

📌 Note: the data was **pre-processed in the code**.  

---

## 🚀 Part 1 — Hypothesis Prioritization  

The file `hypotheses_us.csv` contains **9 hypotheses** with the metrics **Reach**, **Impact**, **Confidence**, and **Effort**.  

Applied frameworks:  
- **ICE** (Impact × Confidence ÷ Effort)  
- **RICE** (Reach × Impact × Confidence ÷ Effort)  

👉 The comparison shows how prioritization changes depending on the method used.  

---

## 🧪 Part 2 — A/B Test Analysis  

The A/B test was conducted, and the results are available in the files:  
- `orders_us.csv`  
- `visitors_us.csv`  

The analysis included:  
- Cumulative revenue by group  
- Cumulative average order value by group  
- Relative difference in cumulative average order value (Group B × Group A)  
- Daily conversion rate per group (orders ÷ visits)  
- Relative difference in cumulative conversion rate (Group B × Group A)  
- 95th and 99th percentiles of orders per user (outlier detection)  
- Scatter plot of order prices  
- 95th and 99th percentiles of order prices  
- Statistical significance tests:  
  - Conversion (raw and filtered data)  
  - Average order value (raw and filtered data)  

---

## 📌 Decisions and Recommendations  

Based on the A/B test results:  

- 🔹 **Group B** outperformed **Group A** in conversion rate, even after removing outliers.  
- 🔹 **Group B** also showed higher cumulative revenue compared to Group A.  
- 🔹 For **average order value**, there is not yet enough statistical evidence to confirm a difference between Group B and Group A.  

✅ **Final Decision:** the test can be concluded, and **Group B should be considered the winner**.  

---
