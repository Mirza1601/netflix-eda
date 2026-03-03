
📺 Netflix Content Analysis (EDA)
📌 Overview

This project performs Exploratory Data Analysis (EDA) on the Netflix Movies and TV Shows dataset to uncover patterns in content distribution, growth trends, genres, ratings, and country contributions.

The goal is to understand how Netflix's content strategy has evolved over time.

🎯 Objectives

Analyze the distribution of Movies vs TV Shows

Study content growth over the years

Identify top contributing countries

Explore dominant genres

Examine ratings distribution

Perform data cleaning and feature engineering

🗂️ Dataset

Source: Kaggle – Netflix Movies and TV Shows Dataset

Contains metadata such as:

Title

Type (Movie / TV Show)

Director

Cast

Country

Date Added

Release Year

Rating

Duration

Genre

Description

Each row represents a single Netflix title.

🧹 Data Cleaning Performed

Converted date_added to datetime format

Extracted year_added and month_added

Parsed duration into numerical and type columns

Handled missing values (filled with "Unknown" where appropriate)

Removed irrelevant columns (e.g., show_id)

📊 Key Exploratory Analysis
1️⃣ Movies vs TV Shows

Compared distribution of content types

Analyzed how this changed over time

2️⃣ Content Growth Trend

Observed rapid growth after 2015

Identified strategic shift toward TV shows

3️⃣ Country Analysis

Identified top contributing countries

Compared content type distribution across countries

4️⃣ Genre Analysis

Extracted and analyzed most common genres

Found dominance of Drama and International content

5️⃣ Ratings Distribution

Analyzed maturity level of Netflix catalog

Observed prevalence of TV-MA and adult-oriented content

🔍 Key Insights

Netflix content increased significantly after 2015

TV Shows have grown faster than Movies in recent years

The United States contributes the largest share of content

Drama is the most dominant genre

Netflix leans more toward mature content categories

🛠️ Tools Used

Python

Pandas

Matplotlib

Seaborn

Google Colab

🚀 Future Improvements

Build predictive model (Movie vs TV Show classification)

Deploy model using Flask (planned in future phase)

Perform sentiment analysis on descriptions
