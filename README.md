# 🛍️ RFM Analysis (Demo with Symbolic Dataset)

This project demonstrates **RFM (Recency, Frequency, Monetary) analysis** using a **symbolic dataset**.  
The goal is to showcase how customer segmentation works with RFM methodology in Python.  

> ⚠️ Note: The dataset here is a small **synthetic sample** for demonstration.  
> The real dataset can be found at [UCI Online Retail](https://archive.ics.uci.edu/ml/datasets/online+retail).

---

## 📊 About RFM Analysis

- **Recency (R):** How recently a customer has purchased (days since last purchase)  
- **Frequency (F):** How often a customer makes purchases  
- **Monetary (M):** How much money a customer spends  

We calculate RFM scores, combine them into segments, and visualize the results.

---

## 🚀 Steps

1. Create/load dataset (symbolic data defined inside Python)  
2. Calculate **R, F, M** metrics per customer  
3. Assign RFM scores using quartiles  
4. Generate RFM segments (e.g., "444" = champions, "111" = lost customers)  
5. Visualize segment distributions  

---

## 🛠️ Tech Stack

- **Python**  
- Pandas, NumPy  
- Matplotlib  

---

## 📸 Example Outputs

### RFM Segment Distribution
Bar chart showing how many customers fall into each RFM segment:  
![RFM Segment Distribution](docs/example_rfm_segment.png)

### RFM Score Distribution
Histogram of overall RFM scores:  
![RFM Score Distribution](docs/example_rfm_score.png)

### Recency vs Monetary
Scatter plot of customers by **Recency vs Monetary**, colored by RFM score:  
![Recency vs Monetary](docs/example_rfm_scatter.png)

---

## 📫 Connect with Me  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/aysemert1/)
