🎬 IMDb Top 250 Movies Web Scraper

A Python-based web scraping project that extracts IMDb’s Top 250 movie details using BeautifulSoup, Requests, and Pandas, and converts them into a structured dataset for analysis.

📌 Project Overview

This project collects movie information from the IMDb Top 250 chart and organizes it into a clean dataset.
It automates the extraction of:

🔹 Movie Titles

🔹 Release Years

🔹 IMDb Ratings

🔹 Movie Duration

🔹 Tags / Genre Labels

🔹 Trending Category

🔹 Direct IMDb Links

All scraped data is stored in a pandas DataFrame and exported as a CSV file, making it ready for analytics, visualization, or machine-learning projects.

🛠️ Technologies Used

Python 3

BeautifulSoup4

Requests

Pandas
🚀 How It Works
1️⃣ Send request to IMDb

A custom User-Agent is used to mimic a real browser.

2️⃣ Parse HTML using BeautifulSoup

Extract all movie blocks and their metadata.

3️⃣ Clean & Organize Data

Store structured information in Python lists.

4️⃣ Build DataFrame

Use pandas to convert raw scraped data into a table.

5️⃣ Export CSV

Save the dataset locally for further use.
📌 Code Snippet
import pandas as pd
from bs4 import BeautifulSoup
import requests

headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0.0 Safari/537.36'
}

url = "https://www.imdb.com/chart/top/"
res = requests.get(url, headers=headers)
soup = BeautifulSoup(res.text, "html.parser")

# Your full scraping logic here...

🧪 Features

✔ Scrapes 250+ movies dynamically
✔ Extracts multiple metadata fields
✔ Cleans and formats dataset automatically
✔ Outputs a ready-to-analyze CSV file
✔ Fully written using your own logic + optimized HTML parsing

📊 Output Example
Title	Year	Rating	Duration	Tag
The Shawshank Redemption	1994	9.3	2h 22m	Drama
🧩 Future Improvements

Add pagination to scrape more IMDb lists

Include movie summaries

Collect director & cast information

Build a Power BI / Tableau dashboard

Make a Streamlit Web App for browsing the dataset

🙌 Author

Aryan Mishra
Python Developer | Data Analyst | Web Scraping Enthusiast
