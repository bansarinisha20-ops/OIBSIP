Customer Segmentation Analysis Using RFM & K-Means

📌 Project Overview

This project analyzes customer purchasing behavior using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering.

The goal is to identify distinct customer segments based on their purchasing behavior and translate the analysis into actionable marketing strategies for customer retention, re-engagement, upselling, and revenue growth.

⸻

🎯 Business Problem

A company may have thousands of customers, but customers do not all have the same purchasing behavior or value.

The objective of this analysis is to answer:

* Which customers are inactive or at risk?
* Which customers purchase regularly?
* Who are the highest-value customers?
* How many customers belong to each segment?
* What marketing strategy should be used for each customer group?

⸻

🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

⸻

🔍 Key Techniques

* Data Cleaning
* RFM Analysis
* Feature Standardization
* Elbow Method
* K-Means Clustering
* Silhouette Score
* Customer Segmentation
* Data Visualization
* Business Insights
* Marketing Recommendations

⸻

📊 RFM Analysis

RFM represents:

Metric	Meaning
Recency	How recently a customer made a purchase
Frequency	How frequently a customer made purchases
Monetary	How much money a customer spent

These three metrics were used as the features for customer segmentation.

⸻

📈 Selecting the Number of Clusters

The Elbow Method was used to determine an appropriate number of K-Means clusters.

The analysis selected 4 clusters (K = 4).

The curve shows a substantial reduction in inertia before the improvement begins to level off, supporting the use of four customer segments.

⸻

✅ Clustering Validation

The resulting clustering model achieved a Silhouette Score of 0.591.

A silhouette score measures how well observations fit within their assigned clusters compared with other clusters. The score indicates reasonably well-separated customer groups in this analysis.

⸻

👥 Customer Segments

The analysis identified four customer segments:

Cluster	Segment	Recency	Frequency	Monetary Value	Customers
0	At-Risk / Low-Value	463.03	2.21	£765.24	1,998
1	Regular Customers	67.01	7.31	£3,009.40	3,841
2	High-Value Customers	25.94	103.71	£83,086.08	35
3	VIP / Top Customers	3.50	212.50	£438,835.79	4

⸻

📊 Customer Distribution

Cluster 1 contains the largest number of customers, followed by Cluster 0. Clusters 2 and 3 contain substantially fewer customers.

⸻

📈 Customer Segment Visualizations

Recency vs Frequency

This visualization shows how customer purchasing frequency varies with recency across the identified clusters.

Frequency vs Monetary Value

This visualization highlights the relationship between purchase frequency and customer monetary value.

⸻

💡 Customer Segment Insights

Cluster 0 — At-Risk / Low-Value Customers

* Average Recency: 463.03 days
* Average Frequency: 2.21 purchases
* Average Monetary Value: £765.24
* Customers: 1,998

Insight: These customers have not purchased recently and have relatively low purchase frequency and spending.

Recommended Action: Use re-engagement campaigns, personalized discounts, email reminders, and limited-time offers to encourage repeat purchases.

⸻

Cluster 1 — Regular Customers

* Average Recency: 67.01 days
* Average Frequency: 7.31 purchases
* Average Monetary Value: £3,009.40
* Customers: 3,841

Insight: This is the largest customer segment. These customers purchase relatively regularly and generate moderate revenue.

Recommended Action: Use cross-selling, product recommendations, loyalty rewards, and personalized promotions to increase purchase frequency and spending.

⸻

Cluster 2 — High-Value Customers

* Average Recency: 25.94 days
* Average Frequency: 103.71 purchases
* Average Monetary Value: £83,086.08
* Customers: 35

Insight: These customers purchase very frequently and generate substantially higher revenue than the regular customer segment.

Recommended Action: Provide VIP rewards, exclusive products, personalized offers, and early access to new products.

⸻

Cluster 3 — VIP / Top Customers

* Average Recency: 3.50 days
* Average Frequency: 212.50 purchases
* Average Monetary Value: £438,835.79
* Customers: 4

Insight: This is the most valuable customer segment. These customers purchase extremely frequently and generate exceptionally high revenue.

Recommended Action: Provide premium VIP treatment, exclusive access, personalized service, special rewards, and priority offers to maximize retention.

⸻

📌 Overall Business Insights

1. Cluster 1 contains the largest number of customers, making it the biggest opportunity for customer retention and upselling.
2. Cluster 0 contains a large group of inactive or low-value customers who could be targeted with win-back campaigns.
3. Clusters 2 and 3 contain very few customers but generate exceptionally high monetary value.
4. Different marketing strategies should be used for different customer segments instead of using the same campaign for everyone.
5. High-value customers should receive retention-focused strategies because losing a small number of these customers could have a significant revenue impact.

⸻

📣 Marketing Strategy

Segment	Strategy
At-Risk / Low-Value	Win-back campaigns, discounts, reminders
Regular Customers	Loyalty programs, cross-selling, personalized recommendations
High-Value Customers	VIP rewards, exclusive products, early access
VIP / Top Customers	Premium service, exclusive access, priority offers

⸻

📁 Project Structure

CUSTOMER_SEGMENTATION_ANALYSIS/
│
├── customer_segmentation_analysis.ipynb
├── online_retail_II.csv
├── README.md
│
├── elbow_method.png
├── customer_segments.png
├── recency_frequency_segments.png
└── frequency_monetary_segments.png

⸻

🏁 Conclusion

RFM analysis combined with K-Means clustering successfully identified four distinct customer segments with different purchasing behaviors and monetary values.

The analysis demonstrates how customer segmentation can transform transaction-level data into actionable business insights. Instead of applying the same marketing strategy to every customer, businesses can use these segments to focus retention, re-engagement, upselling, and VIP strategies where they are most relevant.

⸻

📌 Project Highlights

* 4 customer segments identified
* K-Means clustering applied
* K = 4 selected using the Elbow Method
* Silhouette Score: 0.591
* RFM-based customer profiling
* Business-focused marketing recommendations
* 4 analytical visualizations

---

## Visualizations

### Elbow Method
![Elbow Method](elbow_method.png)

### Number of Customers by Cluster
![Customer Segments](customer_segments.png)

### Recency vs Frequency
![Recency vs Frequency](recency_frequency_segments.png)

### Frequency vs Monetary Value
![Frequency vs Monetary Value](frequency_monetary_segments.png)
