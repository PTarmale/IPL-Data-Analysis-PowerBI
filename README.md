# 🏏 IPL Data Analysis Using Power BI

## 📌 Project Overview

This project analyzes Indian Premier League (IPL) cricket data using Microsoft Power BI. It focuses on player performance, team performance, toss decisions, match results, city-wise matches, venue statistics, and seasonal trends.

The project uses match-level and ball-by-ball datasets to transform raw cricket data into interactive dashboards and meaningful visual insights.

## 🎯 Project Objectives

- Analyze batting and bowling performance.
- Identify top run scorers and wicket-takers.
- Compare IPL team performance and match results.
- Understand toss decisions and their relationship with match outcomes.
- Analyze matches across different cities and venues.
- Explore IPL performance trends across seasons.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- CSV Datasets
- GitHub

## 📂 Dataset Description

The project uses two datasets:

### 1. Matches Dataset

Contains match-level information such as:

- Match ID
- Season, city, and date
- Team 1 and Team 2
- Toss winner and toss decision
- Match winner
- Win by runs and wickets
- Player of the match
- Venue

### 2. Deliveries Dataset

Contains ball-by-ball information such as:

- Match ID and innings
- Batting team and bowling team
- Batsman and non-striker
- Bowler
- Runs scored and extras
- Player dismissed
- Dismissal type
- Fielder

## 📊 Dashboard Pages

The Power BI report contains four interactive dashboard pages.

### 1. IPL Overall Dashboard

Provides an overall summary of IPL tournament statistics.

**Analysis included:**

- Total seasons
- Total runs
- Total matches
- Total wickets
- Total teams
- Matches won by each team
- Runs scored across seasons
- Win percentage by toss decision
- Top run scorers
- Wickets by bowler
- Economy rate by team

**Dashboard Screenshot:**

![IPL Overall Dashboard](./Dashboard_Screenshots/Screenshot%202026-12-05%20194531.png)

### 2. Player Performance Analysis

Focuses on individual batting and player statistics.

**Analysis included:**

- Player and team filters
- Total runs
- Total fours (4s)
- Total sixes (6s)
- Average strike rate
- Player-wise batting runs
- Half-centuries (50s)
- Centuries (100s)
- Fours and sixes by batsman
- Total runs by team
- Player-wise batting statistics and run-outs

**Dashboard Screenshot:**

![Player Performance Analysis](./Dashboard_Screenshots/Screenshot%202026-12-05%20194604.png)

### 3. Team Performance Analysis

Compares team performance and toss-related statistics.

**Analysis included:**

- Toss winner statistics
- Total runs by winning team
- Wins by runs and wickets
- Toss winner versus match winner
- Team-wise toss winner counts
- Venue filter

**Dashboard Screenshot:**

![Team Performance Analysis](./Dashboard_Screenshots/Screenshot%202026-12-05%20194701.png)

### 4. City & Venue Analysis

Explores the distribution of IPL matches across cities and stadiums.

**Analysis included:**

- City and stadium filters
- Matches held in different cities
- City-wise match distribution
- Venue-wise match distribution
- Total matches
- Toss wins by team and city
- Venue and winner comparison

**Dashboard Screenshot:**

![City and Venue Analysis](./Dashboard_Screenshots/Screenshot%202026-12-05%20194720.png)

## ⚙️ Data Cleaning and Transformation

Data preparation was performed using Power Query.

- Promoted the first row as column headers.
- Assigned appropriate data types to columns.
- Cleaned text fields by removing extra spaces and unwanted characters.
- Replaced missing values in numerical run columns with zero.
- Prepared the Matches and Deliveries datasets for analysis.
- Created a relationship between the datasets using Match ID.

## 📐 Data Modelling and DAX

DAX measures were created to calculate important IPL statistics, including:

- Total matches
- Total runs
- Total wickets
- Total fours and sixes
- Total catches and run-outs
- Batting and bowling performance
- Half-centuries and centuries
- Team wins and toss statistics

## 📈 Key Analysis Areas

1. **Player Analysis:** Runs, boundaries, strike rates, half-centuries, centuries, and bowling performance.
2. **Team Analysis:** Match wins, total runs, toss winners, and match outcomes.
3. **Toss Analysis:** Toss decisions and their relationship with match results.
4. **Venue Analysis:** City-wise and stadium-wise match distribution.
5. **Seasonal Analysis:** Changes in runs scored across IPL seasons.

## 💡 Project Outcomes

The dashboards provide an interactive way to explore IPL data and understand:

- Player and team performance.
- Leading batsmen and bowlers.
- Toss decisions and match outcomes.
- Runs scored across different seasons.
- Match distribution across cities and venues.

## 📥 Download Power BI Dashboard

[**Download IPL Dashboard.pbix**](./IPL%20Dashboard.pbix)

Open the PBIX file using Microsoft Power BI Desktop.

## 📁 Repository Structure

```text
IPL-Data-Analysis-PowerBI/
│
├── README.md
├── IPL Dashboard.pbix
│
└── Dashboard_Screenshots/
    ├── README.md
    ├── Screenshot 2026-12-05 194531.png
    ├── Screenshot 2026-12-05 194604.png
    ├── Screenshot 2026-12-05 194701.png
    └── Screenshot 2026-12-05 194720.png
```

## 🚀 How to Use This Project

1. Clone or download this GitHub repository.
2. Open `IPL Dashboard.pbix` using Microsoft Power BI Desktop.
3. If required, update the dataset file paths in Power Query.
4. Refresh the data.
5. Explore all four dashboard pages and their available filters.

## 👩‍💻 Author

**Prachi Tarmale**

GitHub: [PTarmale](https://github.com/PTarmale)

## 🏷️ Skills Demonstrated

`Power BI` `Power Query` `DAX` `Data Cleaning` `Data Transformation` `Data Modelling` `Data Visualization` `Exploratory Data Analysis`

---

**Project:** IPL Data Analysis Using Power BI  
**Category:** Data Analytics  
**Tool:** Microsoft Power BI
