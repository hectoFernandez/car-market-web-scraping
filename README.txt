Programming for Data Science and Artificial Intelligence – Practice Part Two

The folder **practica_2_grupo_02.zip** is structured into **one main folder and two files**.

## 1. Folder: codigo_python

This folder contains the following elements:

### 1.1 Folder: codigo_python_parte_1_actualizado

This folder contains the scripts from **Part 1**, which have been updated because we increased the number of cars collected in order to obtain more data. Additionally, we extracted data from an extra website due to a lack of vehicles in the original sources.

This folder contains two elements:

#### a. Script: Programa_coches.py

This script is the **main file of Part 1**. It contains the function responsible for transforming the collected data into **CSV files** and the calls to the scraping functions.

To run the script, the functions you want to execute must be **uncommented in the main file**.

#### b. Folder: Pagina_coches

This folder contains **one script per website**, each implementing the functions required to perform the web scraping for that specific page.

We created one script per website because the **data extraction process varies depending on the structure of each site**.

The scripts included are:

- **autocasion.py**  
  Script that extracts data from the Autocasion website. This is the **new page we added** in this update.

- **Autoscout24_francia.py**  
  Script that extracts data from Autoscout24, specifically from listings in **France**.

- **Autoscout24_holanda.py**  
  Script that extracts data from Autoscout24, specifically from listings in **the Netherlands**.

- **clicar.py**  
  Script that extracts data from the Clicars website.

- **cochesmobile.py**  
  Script that extracts data from the Cochesmobile website.

- **Flexicar.py**  
  Script that extracts data from the Flexicar website.

- **Ocasion_plus_final.py**  
  Script that extracts data from the OcasionPlus website.

Finally, it is worth mentioning that **the OLX script was removed due to the lack of available data on that website**.

---

## 2. Folder: csv_generados

This folder contains the **CSV files generated after scraping the data from the car websites**.

---

## 3. Folder: transformacion_y_analisis

This folder contains all the materials used to develop the **second part of the project**. It includes both the CSV files used and the notebooks where the **data transformations and visualizations** were performed.

### 3.1 Original CSV files

The following CSV files were initially used:

- autocasion.csv  
- Autoscout24_francia.csv  
- Autoscout24_holanda.csv  
- clicar.csv  
- cochesmobile.csv  
- flexicar.csv  
- ocasionplus.csv  

### 3.2 Cleaned and processed CSV files

These CSV files were generated after cleaning and transforming the original datasets:

- **coches_alemania.csv**  
  Generated from cleaning the dataset `cochesmobile.csv`.

- **coches_holanda.csv**  
  Generated from cleaning `Autoscout24_holanda.csv`.

- **coches_españa.csv**  
  Generated from cleaning and merging the datasets `autocasion.csv`, `clicar.csv`, `flexicar.csv`, and `ocasionplus.csv`.

- **coches_francia.csv**  
  Generated from cleaning `Autoscout24_francia.csv`.

---

### 3.3 Notebooks used for analysis

The following notebooks were created to process and analyze the data:

#### Limpieza.ipynb
This notebook contains the **data cleaning pipeline**. It reads the original CSV files and, in each code block, cleans the corresponding dataset and saves a new processed CSV file.  

This notebook is the **main one**, since it prepares the data for the subsequent analysis.

#### año_pais.ipynb
This notebook reads the processed CSV files and generates **graphs showing the registration year distribution by country**.

Four subplots are created (one per country). For each country, the analysis groups vehicles by **brand and year** to generate the visualizations.

#### kilometraje_precio.ipynb
This notebook reads the processed CSV files and generates **price vs mileage graphs for each brand in the corresponding country**.

Four graphs are generated, each containing two subplots, where **three brands are grouped per subplot**.

To obtain the data, the notebook:
- filters rows corresponding to each brand
- selects the **mileage and price columns**
- removes duplicate values to improve visualization
- generates the final graphs using the **Seaborn library**

#### coches_paises.ipynb
This notebook reads the processed CSV files and **groups the same car brands across different countries**.

A column is added to identify the country of origin. This allows generating graphs that compare **how many units of the same brand are sold in each country**.

---

## Dependencies

The following dependencies were used to develop this project:

- selenium==4.25.0
- webdriver-manager==4.0.2
- matplotlib==3.9.2
- pandas==2.2.3
- seaborn==0.13.2

---

## Additional Files

- **presentacion.pdf**  
  Presentation of the project in PDF format.

- **README.txt**  
  Plain text file explaining the structure of the project folder.
