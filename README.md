# Stock vs Revenue Dashboard 📈

A data extraction and visualization project that pulls historical **stock price** data (via the `yfinance` API) and **quarterly revenue** data (via web scraping with `BeautifulSoup`) for two companies — **Tesla** and **GameStop** — then plots both side by side to visualize how revenue trends line up with stock price movement over time.

This project was built as part of the **[IBM Data Science Professional Certificate](https://www.coursera.org/professional-certificates/ibm-data-science)** on Coursera — specifically, Course 5: *Python Project for Data Science*. I scored **100% on the IBM AI-graded assessment** for this project.

🔗 **Certificate:** [View my Coursera certificate](https://www.coursera.org/account/accomplishments/verify/E6VXQ5YGG26E)

> Note: This was a guided project — IBM provided the assignment structure/instructions and also pre-wrote the `make_graph()` plotting function. All the code for **Questions 1–6** — extracting the stock data, scraping and cleaning the revenue data, and calling the graphing function — was written by me.

---

## What this project does

1. **Extracts stock data** for Tesla (`TSLA`) and GameStop (`GME`) using the `yfinance` library.
2. **Scrapes quarterly revenue data** for both companies from HTML pages using `requests` + `BeautifulSoup`.
3. **Cleans the revenue data** (removes `$`, commas, and empty/null rows).
4. **Builds a dashboard-style graph** for each company showing historical share price and historical revenue stacked together, using a `matplotlib`-based `make_graph()` function (provided by IBM as part of the course) which I called with my cleaned data.

## Results

**Tesla — Share Price vs Revenue**
![Tesla stock and revenue graph](tesla_stock_revenue_graph.png)

**GameStop — Share Price vs Revenue**
![GameStop stock and revenue graph](gamestop_stock_revenue_graph.png)

## Tech stack

- Python 3
- [yfinance](https://pypi.org/project/yfinance/) — stock price data
- [BeautifulSoup4](https://pypi.org/project/beautifulsoup4/) — web scraping
- [pandas](https://pandas.pydata.org/) — data cleaning & manipulation
- [matplotlib](https://matplotlib.org/) — data visualization
- Jupyter Notebook

## Repo structure

```
├── Stock_vs_Revenue_Dashboard.ipynb   # Main notebook with all code
├── tesla_stock_revenue_graph.png      # Output graph screenshot
├── gamestop_stock_revenue_graph.png   # Output graph screenshot
├── requirements.txt                   # Python dependencies + run instructions
└── README.md
```

## About

This was my first hands-on data science project, combining API-based data extraction, web scraping, data cleaning, and visualization into one end-to-end workflow.
