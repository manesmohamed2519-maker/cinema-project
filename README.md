# 🎬 Cinema Ratings Analysis & Audience Preferences

## 📌 Project Overview

Cinema Ratings Analysis is a Big Data and Data Analytics project that explores movie ratings and audience preferences using the **MovieLens 32M dataset**.

The project aims to discover patterns in movie ratings, analyze audience preferences across different genres, identify popular movies, and build a personalized movie recommendation system using Machine Learning.

Using Apache Spark and Python, the project processes and analyzes large-scale movie rating data and transforms it into meaningful insights through data analysis, recommendation algorithms, and interactive visualizations.

## 🎯 Project Objectives

- Analyze movie ratings and audience behavior.
- Explore the most popular and highly rated movies.
- Compare audience preferences across different movie genres.
- Discover rating trends over time.
- Build a personalized movie recommendation system.
- Present insights through an interactive dashboard.

## 📊 Dataset

**MovieLens 32M Dataset**

- Provider: GroupLens Research, University of Minnesota.
- Files used: `movies.csv` and `ratings.csv`.
- Contains movie information and user ratings.

Dataset Link: https://grouplens.org/datasets/movielens/32m/

## ⚙️ Project Workflow

### 1. Data Collection & Integration
- Load movie and rating datasets.
- Use PySpark to process large datasets.
- Join movies and ratings using `movieId`.
- Validate the integrated dataset.
- Save the integrated data in Parquet format.

### 2. Data Preprocessing
- Check missing values and duplicate records.
- Validate rating values (0.5–5.0).
- Convert Unix timestamps into date features.
- Extract movie release years.
- Clean movie titles and genres.
- Perform feature engineering for users and movies.
- Optimize processing using Spark SQL, caching, partitioning, and broadcast joins.

### 3. Exploratory Data Analysis (EDA)
Analyze audience preferences and discover patterns through:

- Rating Distribution Analysis.
- Genre Analysis.
- Most Rated Movies.
- Average Ratings by Genre.
- Movie Rating Trends Over Time.
- Correlation Analysis between user and movie average ratings.

### 4. Machine Learning – Movie Recommendation System

Build a movie recommendation system using **ALS (Alternating Least Squares)** from PySpark MLlib.

The recommendation pipeline includes:
- Preparing user-movie rating data.
- Splitting data into training, validation, and testing sets.
- Training and tuning ALS model parameters.
- Evaluating model performance using RMSE and MAE.
- Comparing ALS recommendations against a baseline model.
- Generating the top 10 movie recommendations for each selected user.

### 5. Interactive Dashboard

Develop a movie analytics dashboard using **Streamlit and Plotly**.

Dashboard features include:
- Movie statistics and key metrics.
- Movie genre comparisons.
- Average ratings by genre.
- Movies released over time.
- Relationship between votes and ratings.
- Movie search and filtering.
- Movie discovery and recommendation results.

## 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Big Data Processing | Apache Spark, PySpark |
| Data Manipulation | Pandas |
| Data Visualization | Matplotlib, Seaborn, Plotly |
| Machine Learning | PySpark MLlib (ALS) |
| Dashboard | Streamlit |
| Development Environment | Google Colab |
| Data Storage | CSV, Parquet |

## 📈 Expected Outcomes

- Better understanding of movie rating patterns.
- Insights into audience preferences and popular genres.
- Identification of highly rated and frequently rated movies.
- A personalized movie recommendation system.
- An interactive dashboard for exploring movie data.

## 🚀 Project Goal

To demonstrate how Big Data technologies, Data Analytics, Machine Learning, and Data Visualization can work together to analyze audience behavior and build an intelligent movie recommendation solution.

---

**Project Name:** Cinema Ratings Analysis & Audience Preferences

**Dataset:** MovieLens 32M

**Domain:** Big Data Analytics | Data Science | Machine Learning | Recommendation Systems
