# Multi-Channel Marketing Performance Analysis 📈

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-orange)
![Data Analytics](https://img.shields.io/badge/Field-Marketing_Analytics-green)

## 📌 Business Overview
This project evaluates the efficiency of a multi-channel digital marketing strategy using a dataset of 500 individual customer interactions. The analysis aims to optimize marketing spend, identify high-value customer segments, and determine the most effective acquisition channels through data-driven insights.

The project addresses four key business challenges:
1. **Efficiency:** Which channels provide the best ROI?
2. **Experimentation:** Is the new campaign variant better than the baseline?
3. **LTV:** Which channels bring in the most profitable customers over time?
4. **Targeting:** How should we segment customers for personalized marketing?

---

## 🛠️ Project Execution Steps

### 1. Channel Performance Evaluation
Calculated key performance indicators (KPIs) to identify high-performing acquisition channels.
* **Metrics:** Click-Through Rate (CTR), Conversion Rate (CVR), and Return on Investment (ROI).
* **Key Finding:** Identified the **Email** channel as a leader in conversion efficiency, while analyzing the overall spend across Search, Social, and Display.

### 2. Campaign Comparison (A/B Testing)
A comparative analysis of different campaign types to justify budget reallocations.
* **Method:** Treated **Branding** as the Control group and **Loyalty** as the Variant.
* **Result:** The **Loyalty** campaign achieved a higher conversion rate, suggesting that retention-focused messaging is currently more effective than broad awareness.



### 3. Customer Lifetime Value (CLV) & CAC Analysis
Shifted focus from short-term revenue to long-term profitability.
* **Formula:** $CLV = \text{AvgOrderValue} \times \text{PurchaseFrequency} \times \text{TenureMonths}$
* **Insight:** While some channels have high customer volume, **Social Media** provides the best **CLV:CAC ratio**, bringing in the most valuable customers relative to the cost of acquisition.



### 4. Value-Based Customer Segmentation
Used quantile-based segmentation to categorize the customer base into three tiers for targeted strategy.
* **Segments:** * 🏆 **High Value:** Frequent buyers with high tenure (Target for Loyalty Programs).
    * ⚖️ **Medium Value:** Steady shoppers (Target for Upselling).
    * 🌱 **Low Value:** New or infrequent shoppers (Target for Re-engagement).

---

## 📊 Key Technologies Used
* **Python** (Data Analysis)
* **Pandas** (Data Manipulation)
* **Matplotlib & Seaborn** (Data Visualization)
* **NumPy** (Mathematical Computations)

---

## 📂 Repository Structure
* `Marketing_data.csv`: Raw dataset containing 500 customer records.
* `Marketing_Analytics_Project.ipynb`: Jupyter Notebook with complete Python workflow.
* `README.md`: Project documentation.

---

## 🚀 How to Use
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/marketing-performance-analysis.git](https://github.com/your-username/marketing-performance-analysis.git)
