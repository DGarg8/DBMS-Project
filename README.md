# Streaming Content Catalog Analysis

## Project Overview

Streaming Content Catalog Analysis is an end-to-end data analytics project that analyzes 9,515 movies available across four major streaming platforms:

- Netflix
- Hulu
- Amazon Prime Video
- Disney+

The project uses Python for data cleaning and preprocessing, MySQL for database management, SQL for data extraction, and Power BI for interactive data visualization and reporting.

## Project Objectives

- Understand and analyze streaming platform catalogs.
- Perform data cleaning and preprocessing using Pandas and NumPy.
- Establish connectivity between Python and MySQL.
- Store structured and cleaned data in a relational database.
- Execute SQL queries through Python.
- Identify meaningful patterns and trends.
- Develop an interactive Power BI report.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| MySQL | Database management |
| MySQL Workbench | Database administration |
| MySQL Connector | Python and MySQL connectivity |
| Power BI | Interactive dashboard and reporting |
| Jupyter Notebook | Python development environment |

## Dataset

The dataset contains 9,515 movie records across four streaming platforms.

**Source:** [Kaggle – Movies on Netflix, Prime Video, Hulu and Disney+](https://www.kaggle.com/datasets/ruchi798/movies-on-netflix-prime-video-hulu-and-disney)

### Dataset Attributes

| Attribute | Description |
|---|---|
| movie_id | Unique movie identifier |
| title | Movie name |
| release_year | Year of release |
| age_rating | Recommended age classification |
| rt_score | Rotten Tomatoes score |
| netflix | Netflix availability |
| hulu | Hulu availability |
| prime_video | Amazon Prime Video availability |
| disney_plus | Disney+ availability |
| platform_count | Number of available platforms |
| exclusive | Availability on only one listed platform |
| release_decade | Release decade |

## Project Workflow

```text
Kaggle Dataset
       |
       v
Python and Pandas
       |
       v
Data Cleaning and Preprocessing
       |
       v
Exploratory Data Analysis
       |
       v
MySQL Database
       |
       v
SQL Queries through Python
       |
       v
CSV Data Extraction
       |
       v
Power BI Report
       |
       v
Business Insights
```

## Data Cleaning and Preprocessing

The following operations were performed during the data preparation stage:

- Loading the CSV dataset using Pandas.
- Understanding dataset dimensions and structure.
- Identifying missing values.
- Checking and removing duplicate records.
- Renaming columns.
- Handling missing age classifications.
- Converting Rotten Tomatoes scores into numerical values.
- Creating additional analytical columns.
- Preparing structured data for MySQL storage.

## MySQL Database Integration

Python is connected to MySQL using the `mysql.connector` library.

### Database Configuration

- Database: `streaming_catalog_beginner`
- Table: `movies`
- Host: `localhost`
- Port: `3306`

The Python notebook contains the necessary instructions for database creation, table creation, data insertion and SQL query execution.

Configure your own MySQL username and password before executing the notebook.

## SQL Analysis

The project includes SQL queries to analyze:

- Total number of movies.
- Movie availability across streaming platforms.
- Average Rotten Tomatoes scores.
- Movie distribution by release year.
- Age-rating distribution.
- Highest-rated movies.
- Exclusive and non-exclusive content.
- Data extraction for Power BI.

## Power BI Dashboard

The Power BI report consists of two interactive pages.

### Page 1 – Catalog Overview

- Total movies KPI card.
- Average Rotten Tomatoes score KPI card.
- Streaming platform comparison chart.
- Movies by release year line chart.
- Age-rating distribution donut chart.

### Page 2 – Detailed Analysis

- Exclusive vs non-exclusive movies pie chart.
- Top 10 highest-rated movies table, including tied scores.
- Interactive release-year range slicer.
- Interactive age-rating dropdown slicer.

## Key Findings

| Metric | Result |
|---|---|
| Total movies analyzed | 9,515 |
| Average Rotten Tomatoes score | 53.55 |
| Streaming platforms analyzed | 4 |
| Exclusive movies | 97.34% |
| Non-exclusive movies | 2.66% |
| Unknown age ratings | 43.90% |
| Largest movie catalog | Amazon Prime Video |
| Highest-rated movie | The Irishman |
| Highest RT score | 98/100 |
| Release-year range | 1914–2021 |

These findings represent the historical dataset and do not necessarily reflect current streaming availability. Exclusivity refers only to availability across the four platforms included in the dataset.

## Project Structure

```text
Streaming-Content-Catalog-Analysis/
|
|-- MoviesOnStreamingPlatforms.csv
|-- Streaming_Content_Catalog_Beginner.ipynb
|-- powerbi_catalog.csv
|-- Streaming_Content_Catalog_Analysis.pbix
|-- Streaming_Content_Catalog_Analysis.pdf
|-- README.md
```

## Installation and Execution

### 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib mysql-connector-python
```

### 2. Configure MySQL

- Install MySQL Server and MySQL Workbench.
- Start the MySQL Server.
- Configure the database credentials in the Python notebook.

### 3. Execute the Python Notebook

- Open the notebook in Jupyter Notebook or VS Code.
- Keep the original dataset in the same directory.
- Execute all cells sequentially.
- Verify the database tables and SQL query results.

### 4. Open the Power BI Report

- Install Power BI Desktop.
- Open the provided `.pbix` file.
- If required, update the CSV data source location.
- Explore the report using interactive slicers.

## Future Scope

- Integrate real-time streaming catalog data.
- Include additional OTT platforms.
- Analyze movie genres and geographical availability.
- Develop a movie recommendation system.
- Implement automated database updates.
- Integrate machine learning for predictive analytics.

## Conclusion

This project demonstrates a complete data analytics workflow, including data collection, cleaning, database integration, SQL analysis and interactive business intelligence reporting.

It highlights how Python, MySQL and Power BI can work together to transform raw data into meaningful analytical insights.

## Author

**Diwakar Garg**

Developed as an academic data analytics project.
