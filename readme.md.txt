# 🎬 Movie Recommendation System (SQL Project)

## 📌 Project Overview

The **Movie Recommendation System** is a SQL-based analytics project designed to generate personalized movie suggestions using **content-based** and **collaborative filtering** techniques implemented directly in **MySQL**.

The project focuses on transforming raw user–movie rating data into meaningful recommendations that improve **user engagement**, **content discovery**, and **platform retention**.

---

## 🎯 Business Objectives

* Increase user engagement and watch time
* Improve recommendation relevance and accuracy
* Help users discover new and relevant movies
* Reduce user drop-off caused by generic suggestions

---

## ❗ Problem Statement

The movie platform lacked a personalized recommendation engine, resulting in generic movie suggestions and poor user experience. The goal was to design a **scalable recommendation system using SQL** that can analyze user preferences and generate tailored movie recommendations.

---

## 🗂️ Data Model (3NF)

The database follows **Third Normal Form (3NF)** to ensure data integrity and query efficiency.

### Tables Used

* **Users** (`user_id`, `username`, `created_at`)
* **Movies** (`movie_id`, `title`, `release_year`, `genre`, `created_at`)
* **Ratings** (`rating_id`, `user_id`, `movie_id`, `rating`, `rating_date`)
* **Genres** (`genre_id`, `genre_name`) *(optional normalization)*

---

## 🔍 Data Analysis Approach

### 1️⃣ Exploratory Data Analysis (EDA)

* Average rating per movie & genre
* Number of ratings per user
* Popular movies based on rating count

### 2️⃣ Content-Based Filtering (SQL)

* Recommend movies similar to those a user rated highly
* Uses **genre matching**, **JOINs**, and **LIKE** operators

### 3️⃣ Collaborative Filtering (SQL Approximation)

* Identify users with similar rating behavior
* Recommend movies liked by similar users
* Implemented using **self-joins**, **aggregation**, and **common high-rated movies**

---

## 📊 Key Insights

* **Action & Sci-Fi** genres receive the highest number of ratings
* **Documentaries** have the highest average ratings
* New users face a **cold start problem** due to lack of ratings
* Popular & highly rated movies are safest initial recommendations

---

## 💡 Business Recommendations

* Use **Content-Based recommendations** for new users
* Switch to **Collaborative Filtering** once users become active
* Prioritize **recently released movies** for freshness
* Track recommendation performance using CTR & ratings

---

## 🚀 Future Enhancements

* Hybrid recommendation model
* Integration with Python / ML for advanced similarity metrics
* JSON-based genre & tag storage
* BI dashboard integration (Power BI / Tableau)
* A/B testing of recommendation strategies

---

## 🛠️ Tools & Technologies

* **MySQL**
* SQL Joins, Subqueries, Window Functions
* Aggregations & Performance Optimization

---

## 📄 Project Files

* `README.md` – Project documentation
* `movie_recommendation_queries.sql` – SQL queries

---

## 🏷️ Keywords

`SQL Project` `Movie Recommendation System` `Content-Based Filtering` `Collaborative Filtering` `MySQL`

---