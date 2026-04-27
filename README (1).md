Project Overview

This project focuses on customer segmentation for a retail store using the K-Means Clustering algorithm. The goal is to group customers based on their purchasing behavior so that businesses can better understand their target audience and improve marketing strategies.

📊 Dataset Description

The dataset used in this project is the Mall Customer Dataset, which contains basic information about customers.

Features:
CustomerID: Unique identifier for each customer
Gender: Male or Female
Age: Age of the customer
Annual Income (k$): Customer’s annual income in thousand dollars
Spending Score (1-100): Score assigned based on purchasing behavior
📁 Sample Data
CustomerID,Gender,Age,Annual Income (k$),Spending Score (1-100)
1,Male,19,15,39
2,Male,21,15,81
3,Female,20,16,6
4,Female,23,16,77
5,Female,31,17,40
6,Female,22,17,76
7,Female,35,18,6
8,Male,23,18,94
9,Male,64,19,3
10,Female,30,19,72
🎯 Objective

The main objective of this project is to:

Identify different groups (clusters) of customers
Understand customer behavior based on income and spending
Help businesses make data-driven decisions
⚙️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
🧠 Methodology
Load and explore the dataset
Select relevant features (Annual Income and Spending Score)
Apply the Elbow Method to find the optimal number of clusters
Train the K-Means Clustering model
Visualize the clusters
📈 Features Used for Clustering
Annual Income (k$)
Spending Score (1-100)
🚀 Expected Output

The algorithm groups customers into clusters such as:

High Income, High Spending
High Income, Low Spending
Low Income, High Spending
Low Income, Low Spending
📌 Conclusion

K-Means clustering helps in identifying meaningful customer segments. This allows businesses to design targeted marketing strategies and improve customer satisfaction.
