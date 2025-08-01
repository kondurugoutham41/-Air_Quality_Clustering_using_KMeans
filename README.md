# 🌫️ Air Quality Clustering using KMeans

This project explores how unsupervised machine learning (KMeans clustering) can be applied to air quality data across Indian cities to identify hidden patterns in pollution levels.

## 📌 Project Objective

To group cities based on similarities in pollutant concentrations such as PM2.5, NO, NO₂, CO, SO₂, and O₃ using KMeans clustering. This helps to interpret pollution trends and identify clusters of cities with similar air quality profiles.

---

## 🧠 Key Concepts

- Unsupervised Learning (KMeans)
- Data Cleaning & Preprocessing
- Feature Scaling (MinMaxScaler)
- Elbow Method & Silhouette Score for `k` selection
- Heatmaps & Cluster Visualization
- City-wise Cluster Distribution Analysis

---

## 📊 Dataset Overview

The dataset contains air quality measurements from various Indian cities, including:

- **ParticulateMatter (PM2.5)**
- **Nitric Oxide (NO)**
- **Nitrogen Dioxide (NO₂)**
- **Carbon Monoxide (CO)**
- **Sulfur Dioxide (SO₂)**
- **Ozone (O₃)**
- **Air Quality Index (AQI)**
- **City and AQI Category**

---

## 🔍 Project Workflow

1. **Data Cleaning** – Handled missing and non-numeric values
2. **Exploratory Data Analysis** – Visualized pollutant correlations
3. **KMeans Clustering** – Applied clustering with best `k` based on:
   - Elbow Method
   - Silhouette Score
4. **Label Assignment** – Added cluster labels back to the dataset
5. **Visualization** – Used heatmaps, bar plots for insights
6. **Interpretation** – Grouped cities by cluster and interpreted results

---

## 📈 Results

- Chose optimal `k` using Silhouette Score (achieved 0.42)
- Identified distinct pollution patterns across clusters
- Cluster summary and city distribution revealed valuable insights

---

## 🛠️ Tools & Libraries

- Python
- Pandas
- NumPy
- Seaborn & Matplotlib
- Scikit-learn

---


## 🧾 Conclusion

This project demonstrates the power of unsupervised learning in environmental data analysis. It opens doors for actionable insights and better decision-making in air quality monitoring.

---

## 🔗 Author

**Konduru Goutham**  
*Beginner Data Science Enthusiast | Open to collaboration & feedback*

---
