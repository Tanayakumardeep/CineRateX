# 🎬 CineRateX – IMDb Top 250 Movie Scraper  

CineRateX is a Python-based data extraction and analysis project that scrapes IMDb’s **Top 250 movies** using **BeautifulSoup**, **Requests**, and **Pandas**.  
The script automates the process of fetching movie titles, release years, IMDb ratings, and star cast details — then exports the data into a structured **CSV file** for further analysis or visualization.  

---

## 🚀 Features  
- Scrapes real-time IMDb Top 250 movie data directly from the IMDb chart page  
- Extracts key details like **Movie Title, Year, IMDb Rating, and Star Cast**  
- Cleans and structures raw HTML data into a **well-formatted CSV dataset**  
- Fully automated — just run the script to get the latest dataset anytime  
- Built using lightweight and widely supported Python libraries  

---

## 🧠 Tech Stack  
- **Language:** Python  
- **Libraries:** BeautifulSoup (bs4), Requests, html5lib, Pandas, re (Regex)  
- **Output Format:** CSV  

---

## ⚙️ How It Works  
1. Fetches IMDb’s HTML data using the `requests` module.  
2. Parses the HTML using **BeautifulSoup** and **html5lib**.  
3. Extracts movie titles, release years, ratings, and cast info using HTML tags and attributes.  
4. Cleans and organizes the extracted data into a structured list of dictionaries.  
5. Converts the data into a **Pandas DataFrame** and saves it as `imdb_top_250_movies.csv`.  

---

## 📊 Output Example  
Each row in the CSV file contains:  

| Rank | Movie Title | Year | Rating | Star Cast |  
|------|--------------|------|---------|------------|  
| 1 | The Shawshank Redemption | 1994 | 9.2 | Frank Darabont, Tim Robbins |  

---

## 💡 Use Cases  
- Building movie recommendation systems  
- Practicing Python web scraping and data cleaning  
- Creating data visualization dashboards  
- Data analysis and pattern recognition in the film industry  

---

