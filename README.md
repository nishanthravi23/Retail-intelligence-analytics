# Retail-intelligence-analytics

Retail data analysis using Python, SQL, SQLite, Power BI, and logging.

## About the Project

In a retail store, not every product sells at the same speed. Some products sell quickly, while others remain in inventory for months or even until the end of the year. Product prices can also change throughout the year, and every purchase and sale has its own costs, including taxes and other expenses.

This made me want to understand how a retail store manages its inventory and how different vendors contribute to its overall performance.

In this project, I analysed retail purchasing, sales, inventory, and vendor data using Python, SQL, SQLite, and Power BI.

The main focus was to find out which vendors were performing well, which vendors were performing poorly, which products were selling quickly, and which products were sitting in inventory without being sold.

## What I Wanted to Find

- Which vendors contribute the most to the store's purchases?
- Which vendors generate better sales and profits?
- Which vendors have poor performance?
- Which products sell quickly, and which ones move slowly?
- Which products remain unsold for a long time?
- How much does the store spend on purchasing products?
- How do selling prices, purchase prices, and taxes affect profitability?
- How much profit does the store make from its products?

## Tools I Used

- **Python:** Data extraction, cleaning, and analysis.
- **Pandas & NumPy:** Working with and preparing the data.
- **SQLite:** Storing and managing the extracted data.
- **SQL:** Querying and analysing vendor and product performance.
- **Power BI:** Creating the final interactive dashboard.
- **DAX:** Creating calculated columns, measures, and performance categories.
- **Python Logging:** Tracking data extraction and database update processes.

## How I Worked on the Project

### 1. Data Extraction

I used Python to extract the required data and load it into the database.

### 2. Automated Data Cleaning

After data extraction, the cleaning process runs automatically.

I used Pandas to handle:
- Duplicate records.
- Missing and null values.
- Incorrect data formats.
- Data preparation for further analysis.

The aim was to prepare clean data for exploratory data analysis.

### 3. Logging System

One of the technical parts I worked on was implementing a logging system in Python.

I used logging to track the data extraction and database update processes.

The logs helped me:
- Track when data extraction starts and finishes.
- Monitor the data cleaning process.
- Check database update activities.
- Identify errors during execution.
- Understand whether each process completed successfully.

This made it easier to follow the entire process instead of manually checking every step.

### 4. Database Management

I used SQLite to store the extracted data and manage the database tables.

### 5. Exploratory Data Analysis

Using Python and SQL, I explored vendor purchases, product sales, pricing, taxes, gross profit, profit margins, and inventory performance.

I also compared vendors and products to understand where the store was performing well and where it needed attention.

### 6. Power BI Dashboard

After completing the analysis, I created an interactive Power BI dashboard to present the results.

## Dashboard Highlights

The dashboard includes:

- **Total Purchase:** Overall spending on products.
- **Gross Profit:** Profit generated from product sales.
- **Profit Margin:** Profit compared with sales.
- **Unsold Stock:** Products remaining unsold.
- **Vendor Purchase Contribution:** How much each vendor contributes to total purchases.
- **Top Vendors by Sales:** Vendors generating higher sales.
- **Top Products by Sales:** Products with better sales performance.
- **Low-Performing Products:** Products with poor sales or profitability.
- **Vendor Performance:** Comparison of vendors based on their overall performance.

## Dashboard Preview

![Vendor Performance Dashboard](images/dashboard_preview.png)

## What I Learned

Working on this project gave me practical experience in:

- Extracting data using Python.
- Automating data cleaning after extraction.
- Handling duplicate and missing records.
- Using Python logging to monitor extraction and database updates.
- Managing data with SQLite.
- Writing SQL queries for analysis.
- Performing exploratory data analysis.
- Creating calculated columns and measures using DAX.
- Building interactive reports in Power BI.
- Understanding inventory, sales, and vendor performance.

## Project Structure

```text
retail-intelligence-analytics/
│
├── data/
├── notebooks/
├── python/
├── sql/
├── powerbi/
├── images/
├── logs/
├── requirements.txt
└── README.md
```

## How to Run the Project

1. Clone this repository.
2. Install the required Python libraries using requirements.txt.
3. Run the data extraction script.
4. Check the logs to follow the extraction and update processes.
5. Explore the cleaned data using the Python notebooks.
6. Run the SQL queries to explore the analysis.
7. Open the Power BI report using Power BI Desktop.

## Author

**Nishanth R.**

Portfolio: https://nishanthux.framer.website/
