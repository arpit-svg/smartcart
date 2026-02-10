🛒 SmartCart Customer Clustering System
📌 Project Overview

SmartCart is a global e-commerce platform that previously relied on generic marketing strategies, resulting in inefficient customer engagement and missed retention opportunities.

This project builds an intelligent customer segmentation system using Agglomerative Hierarchical Clustering to uncover hidden patterns in customer behavior. By analyzing 2,240 customer records with 22 attributes, the system enables data-driven, personalized marketing strategies and helps identify high-value and at-risk customers.

🎯 Objectives

Segment customers based on demographics, spending behavior, engagement, and feedback

Identify high-value customers for retention campaigns

Detect at-risk customers for proactive re-engagement

Provide actionable insights for personalized marketing

📊 Dataset Insights

The dataset is analyzed across four major dimensions:

1. Demographics

Year of Birth

Education

Marital Status

Yearly Income

2. Spending Behavior

Wines

Fruits

Meat

Fish

Sweets

Gold Products

3. Engagement Channels

Website Visits

Catalog Purchases

Store Purchases

4. Feedback & Recency

Days Since Last Purchase (Recency)

Complaint History

🛠️ Technical Implementation
1. Data Preprocessing & Feature Engineering

Date Handling: Converted Dt_Customer using pd.to_datetime to calculate customer tenure

Feature Engineering:

Derived Age from Year_Birth

Simplified Education and Marital_Status categories

Missing Values:

Imputed missing values in the Income column to preserve dataset integrity

Scaling:

Applied StandardScaler to ensure unbiased distance-based clustering

2. Agglomerative Hierarchical Clustering

Unlike K-Means, which requires a predefined number of clusters, Hierarchical Clustering reveals the natural structure of the data.

Linkage Method: Ward linkage (minimizes within-cluster variance)

Optimization:

Dendrograms to visualize cluster merging

Silhouette Score to validate optimal cluster count

Dimensionality Reduction:

Used PCA to project high-dimensional data into 2 components for visualization

🚀 Key Results & Customer Segments

The model successfully identified distinct customer segments:

🔹 High-Value Loyalists

High spending across all product categories

Long-term customers with strong engagement

Ideal targets for loyalty programs and premium offers

🔹 Budget-Conscious Shoppers

High frequency of discount-based purchases

Frequent website visits

Respond well to promotions and deals

🔹 At-Risk Customers

High recency values (long time since last purchase)

History of complaints

Require re-engagement and retention-focused campaigns

📈 Business Impact

Enables personalized marketing strategies

Improves customer retention

Helps prioritize high-value customers

Supports data-driven decision making

🧰 Tech Stack

Python

Pandas & NumPy

Scikit-learn

Matplotlib & Seaborn

SciPy (Dendrograms)
