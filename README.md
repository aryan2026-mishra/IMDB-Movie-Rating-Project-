# 🎬 IMDb Movie Rating Project

> A Python-based web scraping project that extracts movie information from IMDb and transforms unstructured web data into a structured dataset using **Requests, BeautifulSoup, and Pandas**.

---

## 📌 Project Overview

The **IMDb Movie Rating Project** demonstrates a practical web-scraping and data-processing workflow by collecting movie information from IMDb's **Top 250 Movies** page.

The project programmatically retrieves movie data, parses the HTML content, extracts relevant attributes, and organizes the results into a structured **Pandas DataFrame** suitable for further analysis.

This project focuses on the complete data collection pipeline:

**Web Page → HTTP Request → HTML Parsing → Data Extraction → DataFrame → Export**

---

## 🎯 Project Objectives

* Scrape movie information from IMDb using Python.
* Understand how HTML pages can be parsed programmatically.
* Extract structured information from unstructured web content.
* Clean and organize scraped data using Pandas.
* Create a reusable dataset for further analysis.
* Demonstrate practical web-scraping and data-wrangling skills.

---

## 🛠️ Tech Stack

| Technology           | Purpose                                  |
| -------------------- | ---------------------------------------- |
| **Python**           | Programming language                     |
| **Requests**         | Sending HTTP requests                    |
| **BeautifulSoup**    | Parsing and extracting HTML content      |
| **Pandas**           | Data manipulation and DataFrame creation |
| **Jupyter Notebook** | Development and experimentation          |

---

## 🔄 Project Workflow

```text
IMDb Top 250 Web Page
        ↓
   HTTP Request
        ↓
   HTML Response
        ↓
 BeautifulSoup Parser
        ↓
 Extract Movie Information
        ↓
 Data Cleaning & Structuring
        ↓
    Pandas DataFrame
        ↓
     Data Export
```

---

## 📊 Data Collected

The scraper extracts relevant movie-level information such as:

* 🎬 Movie Title
* 📅 Release Year
* ⭐ IMDb Rating
* 🏆 Ranking
* 📋 Other available movie metadata

The extracted information is converted into a structured tabular format using Pandas.

---

## 🧹 Data Processing

After extracting the information from IMDb, the project organizes the scraped records into a Pandas DataFrame.

The workflow includes:

1. Extracting raw information from HTML.
2. Structuring the extracted values into columns.
3. Handling scraped text and formatting.
4. Creating a clean tabular dataset.
5. Exporting the processed data for future analysis.

---

## 💻 Core Python Libraries

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
```

### Basic Scraping Workflow

```python
response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

# Extract required movie information
# Store extracted records
# Convert records into a DataFrame
```

---

## 📈 Potential Analysis

The generated dataset can be further used for exploratory analysis such as:

* Top-rated movies
* Rating distribution
* Movies by release year
* Relationship between ranking and rating
* Highest-rated movies by year
* Distribution of movies across different periods

This makes the scraping pipeline a useful starting point for downstream **data analysis and visualization**.

---

## 📂 Project Structure

```text
IMDB-Movie-Rating-Project/
│
├── IMDB_Movie_Rating_Project.ipynb
├── movies.csv
└── README.md
```

> File names may vary depending on the current version of the repository.

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/aryan2026-mishra/IMDB-Movie-Rating-Project-.git
```

### 2. Navigate to the project

```bash
cd IMDB-Movie-Rating-Project-
```

### 3. Install dependencies

```bash
pip install requests beautifulsoup4 pandas jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and run the cells sequentially.

---

## ⚠️ Web Scraping Considerations

When working with websites, responsible scraping practices are important.

* Respect the website's terms of service.
* Avoid sending excessive requests.
* Use appropriate request intervals when necessary.
* Handle connection and parsing errors gracefully.
* Check the website's current structure before running the scraper.

Web pages can change their HTML structure, so CSS selectors or parsing logic may need to be updated over time.

---

## 🔮 Future Improvements

Possible extensions for this project include:

* Add more movie attributes such as genre, runtime, directors, and votes.
* Implement automated pagination.
* Add error handling and retry mechanisms.
* Store scraped data in MySQL.
* Perform exploratory data analysis using Pandas.
* Create visualizations using Matplotlib or Seaborn.
* Build an interactive Power BI dashboard.
* Schedule periodic scraping to maintain an updated dataset.

---

## 🎓 Key Learning Outcomes

This project demonstrates practical experience with:

* Web Scraping
* HTTP Requests
* HTML Parsing
* BeautifulSoup
* Data Extraction
* Pandas DataFrames
* Data Cleaning
* Data Transformation
* Dataset Creation
* Python Automation

---

## 👨‍💻 Author

**Aryan Mishra**

B.Tech CSE | Data Analyst | Python & SQL | Power BI | Data Analytics
