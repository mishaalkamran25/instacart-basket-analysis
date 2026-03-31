# Instacart Market Basket Analysis — Next-Basket Reorder Prediction

End-to-end data engineering and machine learning pipeline built with **Apache Spark on Databricks** to predict which products a customer is most likely to reorder in their next shopping basket.

This project uses the **Instacart Market Basket Analysis dataset** and implements a production-style analytics workflow using the **Medallion Architecture (Bronze → Silver → Gold)**.

---

# Business Problem

Online grocery platforms rely heavily on **repeat purchases**. Customers frequently reorder staples such as milk, bread, fruit, and household items.

If the platform can accurately predict which items a customer will reorder next, it enables:

- Personalized **“Buy Again” recommendations**
- **Targeted promotions** with limited marketing budget
- **Improved demand forecasting**
- Better **inventory planning**

The goal of this project is therefore:

**Predict the probability that a previously purchased product will appear in a user's next order.**

Formally, for each user–product pair:

P(reorder(u,p,next) = 1 | user purchase history)

Products are then ranked by probability to generate **Top-K recommendations for each user**.

---

# Dataset

This project uses the **Instacart Market Basket Analysis dataset**, originally released by Instacart for data science research.

The dataset contains over **3 million grocery orders** from **200,000+ users**, including:

| File | Description |
|-----|-------------|
| orders.csv | Metadata for each order |
| order_products__prior.csv | Products purchased in prior orders |
| order_products__train.csv | Products purchased in training orders |
| products.csv | Product catalog |
| aisles.csv | Product aisle categories |
| departments.csv | Product department categories |

The dataset captures **sequential purchase behavior**, making it possible to model **customer reorder patterns over time**.

Dataset source:  
https://www.kaggle.com/c/instacart-market-basket-analysis

---

# Project Architecture

The pipeline follows the **Medallion Architecture**, commonly used in modern data platforms.

Bronze Layer  
Raw Instacart CSV datasets are ingested into the data lake.

Silver Layer  
Cleaned and standardized tables are created, including:

- orders
- order_lines_prior
- product_dim

Gold Layer  
Aggregated feature tables and modeling datasets are produced, including:

- user features
- product features
- user-product interaction features
- modeling dataset

---

# Exploratory Data Analysis

Exploratory data analysis was performed using **Spark SQL queries**, with visualizations generated using **Matplotlib**.

Key patterns analyzed include:

- Distribution of **days between orders**
- Order frequency by **hour of day**
- Order frequency by **day of week**
- **Basket size distribution**
- Product popularity and reorder rates
- **User reorder behavior heterogeneity**

These insights guided the feature engineering strategy used for the predictive model.

---

# Feature Engineering

Features were engineered at three levels.

## User Features

These capture overall customer purchasing behavior.

Examples include:

- number of prior orders
- average basket size
- historical reorder rate

## Product Features

These capture product popularity and reorder dynamics.

Examples include:

- total number of purchases
- product reorder rate
- number of unique users purchasing the product

## User–Product Interaction Features

These capture personalized relationships between users and products.

Examples include:

- number of times the user purchased the product
- recency of the last purchase
- reorder frequency for that user–product pair

---

# Machine Learning Model

The project uses **Spark MLlib Logistic Regression** as a baseline model.

The modeling pipeline includes:

- feature assembly
- logistic regression training
- hyperparameter tuning using cross-validation

Hyperparameters tuned include:

- regularization strength
- elastic net mixing
- number of iterations

Training is performed using **Spark ML pipelines**, allowing scalable distributed training on large datasets.

---

# Model Evaluation

The model outputs the **probability of reorder for each user–product pair**.

Predictions are evaluated using ranking-oriented metrics:

| Metric | Purpose |
|------|------|
| ROC-AUC | Measures overall classification separability |
| PR-AUC | Evaluates performance under strong class imbalance |
| Precision@K | Measures accuracy of Top-K recommendations |
| Recall@K | Measures coverage of true reorders |

These metrics evaluate how effectively the system prioritizes products that customers actually reorder.

---

# Business Outputs

The pipeline generates two analytics tables in the **Gold layer**.

## User Propensity Table

Summarizes customer reorder behavior and identifies users with strong repeat purchasing tendencies.

Fields include:

- number of prior orders
- average basket size
- reorder tendency

## Top Reorder Products Table

Identifies products with the strongest repeat demand.

Fields include:

- total purchase count
- reorder rate
- number of unique users

These outputs can support:

- recommendation systems
- marketing campaigns
- demand forecasting
- inventory optimization

---

# ML Experiment Tracking

Model training experiments are tracked using **MLflow** within Databricks.

Each run logs:

- model hyperparameters
- validation metrics
- training configuration

This allows experiments to be compared and reproduced easily.

---


# Running the Project

## Requirements

- Databricks workspace
- Apache Spark
- Python
- MLflow

## Steps

1. Download the Instacart dataset from Kaggle.
2. Upload the files to a Databricks Volume or DBFS location.
3. Update the dataset paths in the notebook.
4. Run the notebook from top to bottom.

---

# Technologies Used

- Apache Spark
- Databricks
- PySpark
- Spark MLlib
- MLflow
- Python
- Matplotlib


