# Real-Time Outbreak Nowcasting (Prototype)

A lightweight system for tracking and modeling infectious disease outbreaks using **public, delayed, and unstructured data**.

This project explores how epidemiological signals can be reconstructed in near real-time when official data is incomplete, sparse, or lagged.

> !!! This is an experimental prototype for methodological exploration.  
> It is **not intended for clinical, operational, or public health decision-making**.

---

## Overview

Outbreak data is inherently delayed:
- Infections occur → symptoms develop → testing → reporting  
- Observed case counts reflect the past, not the present

This project demonstrates how to:
1. Ingest outbreak data from public sources (WHO, news)
2. Structure messy, unstandardized information into a time series
3. Apply **Bayesian nowcasting** to estimate latent (unobserved) infections

---

## System Architecture

    Public Sources

(WHO, news articles, RSS)
│
▼
Data Ingestion Pipeline
(scraping + text parsing)
│
▼
Structured Dataset
(SQLite / Pandas)
│
▼
Bayesian Nowcasting Model
(PyMC)
│
▼
Inferred Epidemic Curves
(with uncertainty intervals)


---

## Features

### Data Pipeline
- Scrapes WHO Disease Outbreak News and news articles
- Extracts:
  - confirmed cases
  - suspected cases
  - deaths
  - report dates
- Handles unstructured text with regex + fallback parsing
- Deduplicates repeated reports
- Stores data in SQLite

### Bayesian Nowcasting Model
- SEIR-inspired compartmental structure
- Explicit modeling of:
  - incubation period
  - reporting delay
  - case fatality rate
- Accounts for **underreporting and delayed observations**
- Outputs:
  - estimated true infections
  - inferred epidemic curve
  - uncertainty (credible intervals)

### Visualization
- Observed vs inferred infections
- Deaths vs latent infections
- Time series with uncertainty bands

---

## Key Concepts

### Nowcasting vs Forecasting

- **Nowcasting**: estimating the current state given delayed data  
- **Forecasting**: predicting future states

This project focuses on **nowcasting**, where the main challenge is correcting for reporting delays and incomplete observations.

---

## Example Output

- Smoothed epidemic curve showing inferred infections
- Wide uncertainty intervals reflecting sparse data
- Divergence between reported vs estimated cases

---

## Tech Stack

- Python
- pandas
- requests / BeautifulSoup
- SQLite
- PyMC (Bayesian modeling)
- matplotlib / plotly

---

## Project Structure

```

/data_pipeline
scraper.py
parser.py
storage.py

/model
seir_model.py
inference.py

/utils
config.py
helpers.py

main.py
