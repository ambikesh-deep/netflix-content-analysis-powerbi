# Netflix Content Catalogue Analysis | Power BI

## Project Overview

An interactive Power BI project exploring Netflix's movie and television catalogue. The project analyzes content composition, geographic distribution, genre popularity, runtime patterns, and data quality.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query (M)
- DAX
- Data modelling and data visualization

## Dataset

Netflix Movies and TV Shows dataset, containing 8,807 records and 12 original columns.

## Report Pages

### 1. Executive Overview
- Total titles, movies and TV shows
- Movie vs TV show composition
- Content rating distribution
- Netflix content additions over time

### 2. Geographic & Genre Analysis
- Top 10 content-producing countries
- Top 10 Netflix genres

### 3. Content Analysis
- Average movie runtime
- Average TV show seasons
- Movie runtime distribution
- TV show distribution by seasons
- Content type and release decade slicers

### 4. Data Quality & Validation
- Invalid content-age records
- Unknown content-age records
- Titles with negative content age
- Content age distribution

## Key Findings

- Total catalogue: 8,807 titles
- Movies: 6,131 (69.62%)
- TV shows: 2,676 (30.38%)
- Average movie runtime: 99.6 minutes
- Average TV show length: 1.8 seasons
- United States is the largest content-producing country in the dataset.
- International Movies is the most frequent genre/category.

## Data Preparation

Power Query was used to clean and transform the source data, handle missing values, correct malformed rating entries, derive date and duration attributes, and create bridge tables for multi-valued country, director and genre fields.

DAX measures were used to calculate catalogue KPIs and analytical metrics.

## Project Files

- `netflix.pbix` — Power BI Desktop project
- `Netflix_Analytics_Portfolio.pdf` — Exported report

## Purpose

This project demonstrates practical skills in data cleaning, transformation, data modelling, DAX calculations, and dashboard development using Power BI.