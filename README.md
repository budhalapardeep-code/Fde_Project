<div align="center">

# ETL Pipeline Through Web Scraping and API Calling

### Five sources → one notebook → one Postgres database

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-DataFrames-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-43B02A?logo=python&logoColor=white)](https://www.crummy.com/software/BeautifulSoup/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?logo=postgresql&logoColor=white)](https://supabase.com/)
[![Rows](https://img.shields.io/badge/rows%20in%20Supabase-165-success)]()

**Pardeep Budhala** · PRN `250200564` · Section 2 · Foundations of Data Engineering (CDS207)

</div>

<div align="center"><sub>

[Overview](#overview) · [The five tasks](#the-five-tasks) · [Pipeline](#the-pipeline) · [Inside a task](#inside-each-task) · [Database](#what-lands-in-supabase) · [Run it](#run-it) · [Repo contents](#repo-contents)

</sub></div>

---

## Overview

One notebook that runs the same three-stage pipeline over five independent sources — four
websites and one public API. Each source is **extracted**, cleaned through several
**transformations**, and **loaded** into an online Postgres database on Supabase.

The interesting part is not the scraping. It is that these are real, awkward sources: prices
split across three HTML elements, ratings injected by JavaScript, counts written with Indian
digit grouping, pages built by React with no static markup, and JSON that needs flattening
before it can become a table.

| | |
|:--|:--|
| **Notebook** | `250200564_Pardeep_Sec2_FDE_project.ipynb` |
| **Presentation** | `250200564_Pardeep_Sec2_FDE_project.pptx` and its PDF export |
| **Database** | Supabase Postgres — 5 tables, 165 rows |

## The five tasks

| # | Source | Type | Data extracted | Rows |
|:-:|:-------|:-----|:---------------|-----:|
| **1** | CarDekho — used cars, Chennai | Web scraping | price, year, kilometres, model, locality | 20 |
| **2** | OYO Rooms — hotels, Chennai | Web scraping | price, star rating, rating count, locality | 20 |
| **3** | BikeHire Chennai — `bikes.php` | Web scraping | rent per day, engine cc, gearbox | 58 |
| **4** | Flipkart — best-selling books | Web scraping | price, star rating, rating count | 39 |
| **5** | Open-Meteo — weather API | API calling | 7-day forecast for four Indian cities | 28 |

## The pipeline

```mermaid
flowchart LR
    A["Website or API"] --> B["EXTRACT<br/>requests · BeautifulSoup<br/>JSON parsing"]
    B --> C["Raw DataFrame<br/>messy, as the source gave it"]
    C --> D["TRANSFORM<br/>rename · dtypes · missing values<br/>duplicates · new columns"]
    D --> E["Clean DataFrame"]
    E --> F["LOAD<br/>CREATE TABLE IF NOT EXISTS<br/>INSERT (append)"]
    F --> G[("Supabase<br/>Postgres")]
    G --> H["Verify<br/>COUNT(*) + rows read back"]
```

| Stage | What happens |
|:--|:--|
| **Extract** | An HTTP request to a website, or a call to a JSON API. Nothing is cleaned — the raw frame keeps whatever the source returned |
| **Transform** | Rename columns, correct data types, handle missing values and duplicates, and derive new columns. Four or five operations per task |
| **Load** | The table is created if it does not exist, then rows go in with `INSERT`. **Append only — never replace, never update** |

## Inside each task

Every task is three slides in the presentation and three blocks in the notebook:

```text
A  Extraction      the request, the parser, and the raw DataFrame
B  Transformation  at least two cleaning operations, shape and dtypes before/after
C  Loading         CREATE TABLE IF NOT EXISTS → INSERT → read the rows back
```

<details>
<summary><b>Task 1</b> — CarDekho used cars</summary>

**URL** · `https://www.cardekho.com/used-cars+in+chennai/page-2`

*Extract:* 20 rows — title, price, year, kilometres, model name, address. The rupee sign, the
number and the word "Lakh" arrive in three separate elements, so the price is reassembled from
the surrounding card text.

*Transform:* rename columns → numeric dtypes → drop rows with no price and duplicate cars →
derive `price_lakh` and `age_years`. 20 × 6 → 20 × 8.

*Load:* `project_task1_cardekho_cars`, 20 rows appended.
</details>

<details>
<summary><b>Task 2</b> — OYO hotels in Chennai</summary>

**URL** · `https://www.oyorooms.com/hotels-in-chennai/`

*Extract:* 20 rows — hotel name, address, price, star rating, rating count. React-built page;
when the static HTML carries no cards, the parser walks the embedded page JSON.

*Transform:* rename → numeric dtypes and one-decimal ratings → fill missing rating counts →
derive `price_per_star`. 20 × 5 → 20 × 6.

*Load:* `project_task2_oyo_hotels`, 20 rows appended.
</details>

<details>
<summary><b>Task 3</b> — BikeHire Chennai</summary>

**URL** · `https://www.bikehirechennai.com/bikes.php`

*Extract:* 58 rows — bike name, rent per day, engine cc, gearbox. A plain PHP page and the
cleanest of the five.

*Transform:* rename → numeric dtypes → standardise the gearbox text and fill blanks →
derive `rent_per_cc`. 58 × 4 → 58 × 5.

*Load:* `project_task3_bikehire_bikes`, 58 rows appended.
</details>

<details>
<summary><b>Task 4</b> — Flipkart best-selling books</summary>

**URL** · `https://www.flipkart.com/books/~best-selling-books/pr?sid=bks`

*Extract:* 39 rows — title, price, star rating, rating count. The count hides inside
parentheses with Indian grouping: `(1,24,532)` is one lakh twenty-four thousand.

*Transform:* rename → one-decimal ratings and integer counts → drop rows with no price and
duplicate titles → derive `rating_band`. 39 × 4 → 39 × 5.

*Load:* `project_task4_flipkart_books`, 39 rows appended.
</details>

<details>
<summary><b>Task 5</b> — Open-Meteo weather API</summary>

**Endpoint** · `https://api.open-meteo.com/v1/forecast` — no key, no signup

*Extract:* four cities (Chennai, Mumbai, Delhi, Bengaluru) × seven days — 28 rows of maximum
and minimum temperature, rainfall and wind speed. Four API calls combined into one frame.

*Transform:* parse the date and derive the weekday → numeric measurements → derive
`temp_max_f` in Fahrenheit → drop the latitude and longitude helper columns → derive
`comfort`. 28 × 8 → 28 × 9.

*Load:* `project_task5_weather_api`, 28 rows appended.
</details>

## What lands in Supabase

| Table | Columns | Rows |
|:--|:--|-----:|
| `project_task1_cardekho_cars` | car_name, price, price_lakh, year, age_years, km_driven, model_name, address | 20 |
| `project_task2_oyo_hotels` | hotel_name, locality, price, star_rating, rating_count, price_per_star | 20 |
| `project_task3_bikehire_bikes` | bike_name, rent_per_day, engine_cc, gearbox, rent_per_cc | 58 |
| `project_task4_flipkart_books` | book_title, price, rating, ratings, rating_band | 39 |
| `project_task5_weather_api` | city, date, weekday, temp_max_c, temp_min_c, temp_max_f, rain_mm, wind_kmph, comfort | 28 |
| | **total** | **165** |

Because each table is created only when missing and every insert is an append, running the
notebook a second time adds another 165 rows rather than destroying the first run.

<details>
<summary><b>Connecting it to your own Supabase project</b></summary>

The credentials in the notebook are placeholders. Fill in your own from
**Project Settings → Database → Connection string → URI**:

```python
SUPABASE_HOST = "aws-0-<region>.pooler.supabase.com"
SUPABASE_PORT = 5432
SUPABASE_DB = "postgres"
SUPABASE_USER = "postgres.<project-ref>"
SUPABASE_PASSWORD = "<your-database-password>"
```

Use the **database password**, not the anon API key — the REST key cannot run `CREATE TABLE`.
Never commit real credentials to a public repository.
</details>

## Run it

```bash
pip install requests beautifulsoup4 pandas psycopg2-binary
```

Open the notebook, paste your Supabase connection details into the second cell, and run all
cells. Five tables appear in Supabase under the `public` schema, and the last cell prints a
verification summary.

<details>
<summary><b>If a Flipkart or OYO task comes back empty</b></summary>

Both sites change how they serve their HTML. If a task extracts zero rows, wait a minute and
run that cell again — the parser already retries on `403`, `429` and `503`, and OYO falls back
to the page's embedded JSON when no cards are present.
</details>

## Repo contents

```text
Fde_Project/
├── README.md
├── 250200564_Pardeep_Sec2_FDE_project.ipynb        the ETL pipeline — 5 tasks, A/B/C each
├── 250200564_Pardeep_Sec2_FDE_project.pptx         the presentation
└── 250200564_Pardeep_Sec2_FDE_project.pptx.pdf     the presentation as PDF
```

---

<div align="center"><sub>

Foundations of Data Engineering (CDS207) · Project

</sub></div>
