# Customer Segmentation using Clustering

This project focuses on customer segmentation using three clustering algorithms: K-Means, Gaussian Mixture Models (GMM), and Hierarchical Clustering. The goal is to group customers based on their Annual Income and Spending Score using the Mall Customers dataset. 

By identifying these groups, businesses can better understand their customers and make data-driven marketing decisions.

---

## Project Overview

Customer segmentation helps in dividing customers into groups that share similar characteristics. It is widely used in marketing and business strategy to identify high-value customers, personalize offers, and improve customer satisfaction.

In this project, three different clustering algorithms are applied and compared based on their clustering performance.

---

## Algorithms Used

### 1. K-Means Clustering
- Divides data into K distinct, non-overlapping clusters.
- Each point belongs to the cluster with the nearest mean.
- Fast and efficient but assumes clusters are spherical.

### 2. Gaussian Mixture Model (GMM)
- A probabilistic approach to clustering.
- Assumes data is generated from multiple Gaussian distributions.
- Allows soft clustering (a data point can belong to multiple clusters with different probabilities).

### 3. Hierarchical Clustering
- Builds a hierarchy of clusters in a tree-like structure.
- Does not require specifying the number of clusters initially.
- Useful for understanding relationships between clusters.

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## Dataset

**Dataset:** Mall_Customers.csv (available on Kaggle)

**Features Used:**
- Annual Income (k$)
- Spending Score (1-100)

These two features are selected to visualize customer groups effectively in a 2D space.

---

## Output

Each clustering method produces a scatter plot where each color represents a distinct customer group.
The saved output images are:

kmeans.png

gmm.png

hier.png

These visualizations help in identifying different customer segments based on income and spending habits.

## Evaluation Metric

**Silhouette Score**
This metric measures how well each data point fits within its cluster compared to others.

Range: -1 to 1

Higher values indicate better-defined clusters.

## Insights

From the clustering analysis:

Customers can be grouped into meaningful segments based on income and spending behavior.

K-Means provides clear boundaries between groups.

GMM offers probabilistic segmentation for overlapping clusters.

Hierarchical clustering reveals relationships between clusters.

These insights can be used to target marketing campaigns, improve customer engagement, and design personalized offers.
