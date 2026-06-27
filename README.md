
# Netflix Data Visualization with AWS QuickSight - Cloud Powered Analytics Dashboard

A data analytics project that leverages AWS QuickSight to analyze and visualize Netflix content data, uncovering trends in content performance, user preferences, and global streaming insights.

## Project Overview

This project uses AWS QuickSight to build interactive dashboards that analyze Netflix datasets. It covers data preparation, cleaning, and visualization to uncover hidden patterns in content trends, movie versus series performance, and global streaming behavior. The goal is to demonstrate how cloud-powered business intelligence tools can drive data-driven decisions for streaming platforms.

Project link: https://www.linkedin.com/posts/vinita-baswant_aws-quicksight-datavisualization-activity-7312315218750062592-kxUF?utm_source=share&utm_medium=member_desktop&rcm=ACoAABpjHZ8B7Eh242YS93_LEpx-FHEw0zNv9ns

## Problem Statement

Streaming platforms like Netflix generate massive amounts of content data that is difficult to analyze manually. This project solves that by using AWS QuickSight to process and visualize Netflix datasets, providing actionable insights into content performance and viewing trends through interactive dashboards.

## Key Features

Interactive Dashboards - Visual analytics for Netflix content trends
Data Processing - Cleaned and prepared Netflix datasets for analysis
Content Trend Analysis - Insights into movie and series performance over time
Global Streaming Insights - Geographic distribution of content availability
Cloud Powered Analytics - Fast and scalable visualization using AWS QuickSight
Business Intelligence - Data-driven insights for content strategy decisions

## Technologies Used

AWS QuickSight - Cloud business intelligence and data visualization
AWS S3 - Storage for Netflix dataset files
AWS Athena - SQL querying on S3 data (optional)
AWS IAM - Access control for QuickSight and data sources
Netflix Dataset - Public dataset containing movies and TV shows data

## Architecture Diagram

Netflix Dataset (CSV)
     |
     |
AWS S3 Bucket (data storage)
     |
     |
AWS QuickSight
     |
     |-- Data Source Connection
     |-- Dataset Preparation and Cleaning
     |-- SPICE In-Memory Engine (fast queries)
     |
     |
Interactive Dashboard
     |
     |-- Content Trends Chart
     |-- Genre Distribution Graph
     |-- Release Year Analysis
     |-- Country-wise Content Map
     |-- Movie vs Series Comparison

## How It Works

1. Download Netflix public dataset in CSV format
2. Upload dataset to AWS S3 bucket
3. Connect AWS QuickSight to the S3 data source
4. Import data into SPICE for fast in-memory processing
5. Clean and prepare data by handling null values and formatting
6. Build visualizations including bar charts, pie charts, and line graphs
7. Combine visuals into an interactive dashboard for analysis

## Results and Impact

Identified top content genres dominating the Netflix library
Discovered content production trends increasing significantly post 2015
Analyzed country-wise content distribution across the platform
Built interactive dashboards enabling dynamic filtering and exploration
Demonstrated how cloud BI tools reduce analysis time significantly

## Setup and Deployment

Prerequisites
AWS Account with QuickSight subscription
Netflix dataset CSV file (available on Kaggle)
S3 bucket for dataset storage

Steps
1. Download Netflix dataset from Kaggle
2. Upload CSV file to an S3 bucket
3. Open AWS QuickSight and create a new dataset
4. Connect to S3 and select the Netflix CSV file
5. Import data into SPICE engine
6. Create visualizations and build the dashboard
7. Publish the dashboard and share insights

## Project Structure

aws-quicksight-netflix
data
  netflix_titles.csv
dashboards
  screenshots/
    content-trends.png
    genre-distribution.png
    country-map.png
README.md

## Author

Vinita Baswant
LinkedIn: https://www.linkedin.com/in/vinita-baswant
GitHub: https://github.com/VinitaBaswant
