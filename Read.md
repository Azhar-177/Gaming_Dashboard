# 🎮 Global Video Game Industry Analytics Dashboard (Power BI)

---

## 📊 Project Overview

This project is a **comprehensive Power BI dashboard solution** designed to analyze the global video game industry across multiple dimensions including:

* Sales Performance
* Platform Performance
* Player Engagement
* Revenue & Profit Analysis

The dashboard simulates a **real-world business intelligence system** used by gaming companies, publishers, and analysts to monitor performance, identify trends, and drive strategic decisions.

**Domain:** Gaming Industry Analytics
**Tool Used:** Power BI

---

## ❗ Problem Statement

The video game industry generates massive amounts of data across platforms, genres, and regions. However, organizations face challenges such as:

* Lack of centralized performance tracking
* Difficulty identifying top-performing games and platforms
* Limited visibility into player engagement behavior
* Inefficient revenue and profitability analysis

This project addresses these issues by delivering a **data-driven, interactive analytics dashboard**.

---

## 🎯 Objectives

* Analyze global video game sales trends
* Identify top-performing games and genres
* Evaluate platform-wise performance
* Understand player engagement behavior
* Analyze revenue, cost, and profitability
* Provide actionable insights for decision-making

---

## 📂 Dataset Description

The dataset consists of **1000+ video game records** with the following attributes:

| Column Name      | Description                             |
| ---------------- | --------------------------------------- |
| Game Name        | Name of the video game                  |
| Genre            | Action, RPG, FPS, Sports, etc.          |
| Platform         | Mobile, PC, Xbox, PlayStation, Nintendo |
| Year             | Release year                            |
| Region           | NA, EU, Asia, Others                    |
| Global Sales     | Total units sold globally               |
| Revenue          | Total revenue generated                 |
| Cost             | Production & marketing cost             |
| Profit           | Revenue - Cost                          |
| Player Count     | Number of active players                |
| Average Playtime | Avg gameplay hours                      |
| Critic Score     | Professional ratings                    |
| User Score       | Player ratings                          |
| Game Mode        | Single-player / Multiplayer / Co-op     |

**Data Source (assumed):**

* Kaggle datasets
* Gaming industry reports
* Synthetic data for simulation

---

## 📈 Key Metrics / KPIs

* **🎯 Total Active Players:** 26 Billion
* **🎮 Total Games:** 1000
* **🌍 Total Global Sales:** 4.58 Billion units
* **💰 Total Revenue:** 181.48 Million
* **📊 Total Profit:** 99.38K
* **📦 Total Units Sold:** 5 Billion
* **⏱ Average Playtime:** 61.73 hours
* **⭐ Average User Score:** 8.01
* **🧠 Average Critic Score:** 8.40

---

## 📊 Dashboard Features

### 🟢 1. Industry Overview

* High-level KPIs
* Key insights summary
* Executive overview of gaming industry

---

### 🌍 2. Game Sales Performance

* Regional sales distribution (Map)
* Year-wise sales trend (Line chart)
* Top games by global sales (Bar chart)
* Platform-wise sales comparison
* Filters:

  * Platform
  * Genre
  * Year

---

### 🎮 3. Top Game Performance

* Top-selling game: **Red Dead Redemption 2**
* Most played game: **Rocket League**
* Genre-wise sales distribution (Donut chart)
* Critic score vs global sales (Scatter plot)
* Top 10 best-selling games
* Revenue trend of top games

---

### 💰 4. Revenue & Profit Analysis

* KPIs: Revenue, Cost, Profit, Profit Margin
* Publisher contribution (Treemap)
* Revenue trend over time
* Revenue vs Profit scatter analysis
* Top profitable games

---

### 🕹 5. Platform Performance Analysis

* Top platform: **Mobile**
* Platform-wise revenue comparison
* Regional sales distribution by platform
* Platform market share (Donut chart)
* Platform sales comparison (Bar chart)

---

### 👥 6. Player Engagement Insights

* Average playtime by genre
* Critic score vs user score comparison
* Game mode distribution (Single vs Multiplayer)
* Top games by active players
* KPIs:

  * Total players
  * Avg playtime
  * User score

---

## 🔍 Insights & Findings

* 🎯 **Mobile gaming dominates the market**, leading in both sales and user base
* 🔫 **Action and Shooter genres** generate the highest sales globally
* 🏆 *Red Dead Redemption 2* is the top-selling game, indicating strong AAA performance
* 🎮 Multiplayer and online games show **higher engagement and playtime**
* 📈 Sales show steady growth with a slight dip followed by recovery
* 💡 Publishers like Activision, EA, and Rockstar contribute significantly to revenue
* ⚖️ Strong positive correlation between **revenue and profit**
* ⭐ Higher critic scores generally align with better sales performance

---

## 🛠 Tools & Technologies Used

* **Power BI** → Dashboard creation & visualization
* **Power Query** → Data transformation
* **DAX (Data Analysis Expressions)** → Calculations & KPIs
* **Excel / CSV** → Data source

---

## 🧹 Data Cleaning & Transformation

* Removed missing/null values
* Standardized genre and platform categories
* Created relationships between tables
* Generated calculated columns:

  * Profit = Revenue - Cost
* Applied filters and slicers for interactivity
* Built star schema data model

---

## 🧮 DAX Measures (Sample)

```DAX
Total Revenue = SUM(Games[Revenue])

Total Profit = SUM(Games[Profit])

Total Sales = SUM(Games[Global_Sales])

Average Playtime = AVERAGE(Games[Playtime])

Profit Margin = DIVIDE([Total Profit], [Total Revenue], 0)

Total Players = SUM(Games[Player_Count])

Average User Score = AVERAGE(Games[User_Score])
```

---

## 📁 Repository Structure

```
📁 Video-Game-Analytics-Dashboard
 ┣ 📂 Dataset
 ┃ ┗ 📄 video_game_data.csv
 ┣ 📂 Images
 ┃ ┗ 📄 dashboard_screenshots.png
 ┣ 📂 PBIX File
 ┃ ┗ 📄 Global Video Game Industry Overview.pbix
 ┣ 📜 README.md
```

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open in **Power BI Desktop**
3. Navigate through dashboard pages
4. Use filters (Platform, Genre, Year)
5. Interact with visuals for deeper insights

---

## 📸 Screenshots

Add your dashboard images here:

* Industry Overview
* Sales Performance
* Top Game Analysis
* Revenue & Profit Analysis
* Platform Performance
* Player Engagement

---

## 🔮 Future Improvements

* Integrate real-time gaming data APIs
* Add predictive analytics (forecasting sales)
* Include user segmentation analysis
* Build drill-through reports for deep insights
* Deploy dashboard on Power BI Service

---

## 👤 Author

**Name:** Azhar Mansuri
**Role:** Data Analyst | Data Science Enthusiast

* 🔗 LinkedIn: *www.linkedin.com/in/azhar-mansuri177*

---

## ⭐ Project Highlights

✔ End-to-end BI project
✔ Real-world business use case
✔ Interactive & professional dashboard
✔ Strong portfolio project for data analyst roles

---

✨ *This project demonstrates strong skills in data visualization, business analysis, and Power BI development.*
