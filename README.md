 🎬 **Netflix Data Analysis**

An end-to-end data analysis project that cleans the Netflix Titles dataset with Python, stores it in PostgreSQL, and visualizes it in an interactive dashboard by Power BI.

## 📌 Project Overview

This project explores how Netflix content is distributed by type, rating, genre, country, and release year. The goal is to turn raw, messy data into clear insights through data cleaning, SQL, and dashboard design.

## 📊 Key Insights

- 🎥 **Movies dominate** the platform at roughly 68% of all titles
- 📈 **Strong growth** in content added after 2015
- 🔞 **TV-MA and TV-14** are the most common ratings
- 🌍 **The USA** contributes the most content

## 🛠 Tools & Technologies

| Purpose | Tool |
|---|---|
| Data cleaning | Python (pandas) |
| Database | PostgreSQL |
| Visualization | Power BI |

## 🧹 Data Cleaning Steps

1. Loaded the CSV with `pandas`
2. Filled missing `director` values with `"Not Mentioned"`
3. Fixed rows where the duration was stored in the `rating` column, and set their rating to `"Unavailable"`
4. Converted `date_added` to a proper datetime format
5. Created new `year_added` and `month_added` columns
6. Exported the cleaned data and loaded it into PostgreSQL


## 🚀 What I Learned

- Handling missing and misplaced data with pandas
- Working with dates and nullable integer types
- Moving data from Python into a SQL database
- Designing a dashboard that tells a clear story


I'm open to **data analyst opportunities** and feedback.

- LinkedIn:(https://www.linkedin.com/in/hamsaveni-manjunatha-2337251b9/)
