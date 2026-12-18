# Netflix Content Catalogue Analysis | Power BI

An end-to-end Power BI portfolio project analysing Netflix's movie and TV show catalogue using Power Query, data modelling, DAX, and interactive dashboard visualisations.

## Project Overview

This project explores Netflix's content catalogue to understand its composition, geographical distribution, genre preferences, content additions over time, and data quality.

The analysis is built using the Netflix Movies and TV Shows dataset, containing **8,807 titles**.

## Dashboard Preview

### 1. Executive Overview

![Executive Overview](screenshots/01-executive-overview.jpg)

Highlights:
- 8,807 total titles
- 6,131 movies (69.62%)
- 2,676 TV shows (30.38%)
- Content rating distribution
- Netflix content additions over time

### 2. Geographic & Genre Analysis

![Geographic Analysis](screenshots/02-geographic-analysis.jpg)

Highlights:
- Top 10 content-producing countries
- Top 10 Netflix genres
- Geographic distribution of catalogue titles

### 3. Content Analysis

![Content Analysis](screenshots/03-content-analysis.jpg)

Highlights:
- Average movie runtime: 99.6 minutes
- Average TV show length: 1.8 seasons
- Movie runtime distribution
- TV show distribution by seasons
- Interactive content type and release decade filters

### 4. Data Quality & Validation

![Data Quality Check](screenshots/04-data-quality-check.jpg)

Highlights:
- Content age validation
- Identification of invalid and negative content ages
- Identification of unknown content ages
- Valid content age distribution

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualisation
- **Power Query (M)** – Data cleaning, transformation, and preparation
- **DAX** – Measures, calculated columns, and analytical calculations
- **Data Modelling** – Bridge tables for country, genre, and director analysis
- **Microsoft Excel / CSV** – Source data handling

## Data Preparation & Modelling

Key preparation steps included:

- Correct CSV parsing and column type assignment.
- Text cleaning and trimming.
- Date conversion using the appropriate locale.
- Extraction of movie runtime and TV show season values.
- Creation of release decade and date-added attributes.
- Identification and correction of malformed rating values.
- Creation of bridge tables for multi-valued country, genre, and director fields.
- Creation of analytical measures using DAX.

## Key DAX Measures

Examples of measures developed:

- Total Titles
- Total Movies
- Total TV Shows
- Movie Percentage
- TV Shows Percentage
- Titles Added
- Average Movie Runtime
- Average TV Show Seasons

## Project Files

| File | Description |
|---|---|
| `netflix.pbix` | Power BI Desktop project file |
| `Netflix_Analytics_Portfolio.pdf` | Dashboard portfolio PDF |
| `screenshots/` | Dashboard preview images |

## Key Findings

- Movies account for approximately 69.62% of the catalogue.
- TV shows account for approximately 30.38%.
- The United States leads the catalogue by country representation.
- International Movies and Dramas are the most represented genres in the dataset.
- The average movie runtime is approximately 99.6 minutes.
- Most TV shows in the catalogue have one season.

## Purpose

This project demonstrates practical skills in data cleaning, transformation, data modelling, DAX calculations, and dashboard development through a real-world entertainment catalogue analysis.

