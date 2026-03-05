# Used Car Web Scraping & Market Analysis

## Overview

This project focuses on **web scraping second-hand car listings** from several European online marketplaces and performing **data cleaning and exploratory data analysis** to understand price patterns and market behavior.

The goal is to collect comparable vehicle listings (brand, model, year, mileage, price) and analyze how different variables influence the **depreciation and value of used cars across countries**.

This project combines **web scraping, data processing and data analysis** techniques using Python.

---

## Project Objectives

* Extract vehicle listings from multiple online marketplaces.
* Clean and standardize the collected data.
* Compare used car markets across different countries.
* Analyze price patterns based on:

  * mileage
  * vehicle age
  * brand
  * country
* Identify depreciation trends and market differences.

---

## Technologies Used

* Python
* Selenium
* WebDriver Manager
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## How to Run the Project

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the scraping scripts

The main scraping entry point is:

```bash
python src/Programa_coches.py
```

Some scripts inside `src/pages` can be enabled or disabled depending on the website you want to scrape.

---

### 3. Run the analysis

Open the notebooks located in the `notebooks/` folder using Jupyter Notebook or VS Code.

Key notebooks include:

* **Limpieza.ipynb** → main data cleaning process
* **año_pais.ipynb** → analysis by country and car age
* **kilometraje_precio.ipynb** → price vs mileage analysis
* **coches_paises.ipynb** → comparison of brands across countries

---

## Main Insights

The analysis highlights several interesting trends:

* Car prices decrease significantly as mileage increases.
* Different brands show different depreciation curves.
* Market demand varies across countries.
* Some brands maintain higher residual value than others.

These results help better understand **how the second-hand car market behaves in different European regions**.

---

## Documentation

The project presentation is available in:

```
presentacion.pdf
```

This document explains the methodology, data collection process and the main conclusions of the study.

---

## Academic Context

This project was developed as part of the **Data Science and Artificial Intelligence degree**, combining techniques from:

* web scraping
* data processing
* exploratory data analysis

---

