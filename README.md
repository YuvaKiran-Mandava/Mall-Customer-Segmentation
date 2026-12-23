# Mall Customer Segmentation (K-Means Clustering)

Customer segmentation project using mall membership card data (`Mall_Customers.csv`) to identify **Target Customers** for marketing campaigns.

## Key Results
- **Dataset:** 200 customers · 5 features · 0 missing values · 0 duplicates
- **Optimal Clusters:** `K = 5` (confirmed by Elbow Method and Silhouette Score of **0.5547**)
- **Primary Target Segment (Cluster 1 — Target Customers / VIP):** 39 customers (**19.5%**), avg income **$86.5k**, avg spending score **82.1**

## Visualizations
![EDA Distributions](eda_distributions.png)
![Optimal K Evaluation](optimal_k_evaluation.png)
![Customer Segments](target_customers_segments.png)

## Files
- `mall_customer_segmentation.ipynb` — Full step-by-step Google Colab notebook
- `Mall_Customers_Segmented.csv` — All 200 customers with assigned clusters and segments
- `Target_Customers_List.csv` — Filtered list of 39 VIP target customers
