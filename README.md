# Exploratory Data Analysis on Amazon Prime TV Shows and Movies Data
Amazon Prime Video Data Analysis & Visualization

Project Overview
This project focuses on Exploratory Data Analysis (EDA) and data visualization of Amazon Prime Video titles to uncover insights related to content distribution, ratings, runtime, and audience engagement.
The analysis is performed using Python (Pandas, Plotly, Seaborn), and an interactive dashboard is built using Tableau for business-level insights.

Objectives
- Analyze content distribution across age certifications and genres
- Understand relationships between IMDb ratings, runtime, and votes
- Identify patterns and trends in Amazon Prime content
- Build an interactive Tableau dashboard for insights and storytelling

Tech Stack
- Python
- Pandas (Data Cleaning & Analysis)
- NumPy
- Seaborn & Matplotlib (Static Visualizations)
- Plotly (Interactive Visualizations)
- Tableau (Dashboard & Data Storytelling)

Datasets:
Source: titles.csv, credits.csv

Key Features:
- Name
- Id
- Title
- Genre
- Age Certification
- Runtime
- IMDb Rating
- IMDb Votes
- Release Year

Exploratory Data Analysis (Python, pandas):
Data Preprocessing:
- Handled missing values
- Removed duplicates
- Standardized columns
Actionable Insights:
- Most content added after 2015
- Drama and Comedy dominate
- Increase in regional content
- Ratings distribution shows audience preference trends
- Growth in content production over years

Categorical Analysis:
Count Plot → Distribution of titles by age certification
Bar Plot → Average runtime across certifications
Stacked Bar Chart → Certification vs Content Type
Heatmap → Relationship between certification and type

Advanced Visualizations:
Gauge Charts → Average runtime per certification
Bubble Chart → IMDb Rating vs Runtime vs Votes
Pairplot → Relationships between numerical features

Key Insights:
- Certain certifications (e.g., TV-MA, TV-14) dominate the platform
- No strong linear relationship between runtime and IMDb rating
- Titles with higher votes tend to cluster around mid-to-high ratings

Tableau Dashboard
Dashboard Features
1. Interactive filters (Genre, Certification, Type)
- KPI metrics:
- Total Titles
- Average IMDb Rating
- Average Runtime

2. Visualizations:
- Content distribution
- Rating vs Runtime analysis
- Popularity trends (IMDb votes)
