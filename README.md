# 🏏 IPL Data Analysis Using Power BI

## 📌 Project Overview

This project analyzes Indian Premier League (IPL) cricket data using Microsoft Power BI. It focuses on player performance, team performance, toss decisions, match results, city-wise matches and stadium statistics.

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
- CSV datasets

## 📂 Dataset Description

The project uses two datasets:

### 1. Matches Dataset

Contains match-level information such as:

- Match ID
- Season
- City and date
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

The Power BI report contains four dashboard pages.

### Page 1: IPL Overall Dashboard

Provides a summary of IPL tournament statistics.

**Analysis included:**
- Total seasons
- Total runs
- Total matches
- Total wickets
- Total teams
- Matches won by team
- Runs scored over the years
- Win percentage by toss decision
- Top run scorers
- Total wickets by bowler
- Economy rate by team

![IPL Overall Dashboard](Dashboard_Screenshots/overall_dashboard.webp)

### Page 2: Player Performance Analysis

Focuses on individual batting and player statistics.

**Analysis included:**
- Player name and team filters
- Total runs
- Total fours (4s)
- Total sixes (6s)
- Average strike rate
- Player-wise batting runs
- Half-centuries (50s)
- Centuries (100s)
- Total fours and sixes by batsman
- Total runs by team
- Player-wise batting statistics and run-outs

![Player Performance Analysis](Dashboard_Screenshots/player_performance.webp)

### Page 3: Team Performance Analysis

Compares team performance and toss-related statistics.

**Analysis included:**
- Toss winner statistics
- Total runs by winning team
- Wins by runs and wickets
- Toss winner versus match winner
- Team-wise toss winner counts
- Venue filter

![Team Performance Analysis](Dashboard_Screenshots/team_analysis.webp)

### Page 4: City & Venue Analysis

Explores the distribution of IPL matches across cities and stadiums.

**Analysis included:**
- City and stadium filter
- Matches held in different cities
- City-wise match distribution
- Venue-wise match distribution
- Total matches
- Toss wins by team and city
- Venue and winner comparison

![City and Venue Analysis](Dashboard_Screenshots/venue_analysis.webp)

## ⚙️ Data Cleaning and Transformation

Data preparation was performed using Power Query.

- Promoted the first row as column headers.
- Assigned appropriate data types to columns.
- Cleaned text fields by removing extra spaces and unwanted characters.
- Replaced missing values in numerical run columns with zero.
- Prepared the Matches and Deliveries datasets for analysis.
- Created a relationship between the two datasets using Match ID.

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

The project explores the following areas:

1. **Player Analysis:** Batting runs, boundaries, strike rates, half-centuries, centuries and bowling performance.
2. **Team Analysis:** Match wins, total runs, toss winners and match outcomes.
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

## 📁 Repository Structure

```text
IPL-Data-Analysis-PowerBI/
│
├── IPL_Dashboard.pbix
│
├── Dataset/
│   ├── matches.csv
│   └── deliveries.csv
│
├── Dashboard_Screenshots/
│   ├── overall_dashboard.webp
│   ├── player_performance.webp
│   ├── team_analysis.webp
│   └── venue_analysis.webp
│
└── README.md
```

## 🚀 How to Use This Project

1. Clone or download this GitHub repository.
2. Open `IPL_Dashboard.pbix` using Microsoft Power BI Desktop.
3. If required, update the dataset file paths in Power Query.
4. Refresh the data.
5. Explore the four dashboard pages and available filters.

## 👩‍💻 Author

**Data Analyst Portfolio Project**

GitHub: [PTarmale](https://github.com/PTarmale)

## 🏷️ Skills Demonstrated

`Power BI` `Power Query` `DAX` `Data Cleaning` `Data Transformation` `Data Modelling` `Data Visualization` `Exploratory Data Analysis`

---

**Project:** IPL Data Analysis Using Power BI  
**Category:** Data Analytics  
**Tool:** Microsoft Power BI