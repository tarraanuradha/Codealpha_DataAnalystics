# CodeAlpha Data Analytics Internship

This repository contains my Data Analyst internship project completed at **CodeAlpha**, covering exploratory data analysis and data visualization on a retail sales dataset using **Python**.

## 📌 Project Overview

The project was structured into 2 tasks, simulating a real-world data analytics workflow — from understanding raw data to turning it into clear, visual business insights.

## 🧩 Task 2: Exploratory Data Analysis (EDA)

- Loaded and explored the Superstore dataset (9,994 rows, 21 columns)
- Checked data structure, data types, and missing values (zero missing values found — data was already clean)
- Ran statistical summaries to see the range of sales, profit, and discount
- Answered 4 business questions using groupby(): top-selling category, most profitable region, biggest loss-making orders, and which sub-category loses money overall
- Found key anomaly: **Tables sub-category lost $17,725** overall, despite selling regularly
- Wrote findings and a business recommendation to review discounting on Tables

## 🧩 Task 3: Data Visualization

- Built bar charts: Sales by Category, Profit by Region, Profit by Sub-Category
- Built a scatter plot comparing Discount vs Profit (correlation: **-0.22** — profit drops as discount increases)
- Visuals confirmed the Task 2 findings and made the Tables issue immediately visible without reading raw numbers
- Recommended reviewing discounts above 20–30%, especially on Tables

## 🔑 Key Insights

- Technology is the top-selling category ($836K), closely followed by Furniture and Office Supplies
- West region is the most profitable ($108K) — nearly 3x higher than Central ($40K)
- Tables is the only sub-category losing money overall
- Copiers is the most profitable sub-category (+$55,617)

## 🛠 Tools Used

Python · pandas · matplotlib · seaborn · Jupyter Notebook

## 📊 Dataset

Sample Superstore dataset (sourced from Kaggle)

## 🏢 About CodeAlpha

CodeAlpha is an ed-tech platform offering internship programs in fields like data science, web development, and machine learning, aimed at giving students hands-on, real-world project experience.

*This project was completed as part of my Data Analytics Internship at CodeAlpha.* #CodeAlpha #DataAnalytics
