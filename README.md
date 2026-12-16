# ETL Pipeline Through Web Scraping and API Calling

**Name:** Karthik  
**PRN:** Add your PRN  
**Section:** Add your section  
**Course:** Foundations of Data Engineering

## Project overview

This project demonstrates an end-to-end ETL pipeline. It extracts data from four websites and one API, cleans and transforms the data with Python, saves CSV files, and appends the results to tables in a Supabase PostgreSQL database.

## Data sources and tasks

| Task | Source | Data collected | Supabase table |
|---|---|---|---|
| 1 | CarDekho | Used cars listed in Chennai | `cardekho_used_cars` |
| 2 | Flipkart | Best-selling books | `flipkart_books` |
| 3 | Flipkart | Smart TVs | `flipkart_tv` |
| 4 | BikeHire Chennai | Bike rental listings | `bikehire_chennai` |
| 5 | JSONPlaceholder API | User records | `api_data` |

The source websites can change their pages and listings, so new runs may produce different records.

## ETL process

### Extract

The notebook uses `requests` and `BeautifulSoup` to retrieve and parse website pages. The API task calls the JSONPlaceholder users endpoint and reads the JSON response.

### Transform

The notebook cleans each dataset before loading it. Depending on the task, transformations include converting prices, ratings, years, rental rates, and engine sizes to numeric values; removing duplicate or incomplete records; and flattening nested API fields and renaming columns.

### Load

The cleaned data is saved as CSV files in the `outputs/` folder and appended to the corresponding Supabase table using Pandas and SQLAlchemy. The notebook then displays recently loaded records to check the results.

> The load step uses append mode. Running the load cells again adds the records again.

## Files

- `Karthik_FDE_project.ipynb` — notebook containing the five ETL tasks.
- `requirements.txt` — Python packages needed to run the notebook.
- `verify.sql` — read-only SQL queries for checking the Supabase tables.
- `outputs/` — CSV files and the generated dashboard image, created when the notebook runs.

## Setup and run

1. Install Python and Jupyter Notebook.
2. Install the project packages:

   ```bash
   python -m pip install -r requirements.txt
