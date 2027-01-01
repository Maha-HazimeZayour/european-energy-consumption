# European Energy Consumption: Azure SQL, Python and Tableau

How does electricity use differ between 15 Western European countries, and what changed in the first lockdown of 2020?

This project loads 18 million rows from an Azure SQL database, cleans them in Python and shows the results in charts and a Tableau dashboard.

![Electricity use in April 2020 compared with April 2019](images/april_2020.png)

## Main findings

- **The first lockdown reduced electricity use in most countries.** In April 2020, Italy used 21% less than in April 2019, and France 19% less. In Denmark, Sweden and Switzerland, the change was 2% or less.
- **Germany used the most electricity, but France had the highest peak:** 94.5 gigawatts on 28 February 2018.
- **Norway used the most per person:** 24.9 MWh in 2019, more than five times as much as the United Kingdom (4.5 MWh).
- **Norway and Sweden have the most similar pattern** (correlation of 0.96). Both use more than 50% more electricity in winter than in summer.

![Electricity use per person in 2019](images/consumption_per_person.png)

## Architecture

```mermaid
flowchart LR
    A[CSV files] --> B[Azure Blob Storage]
    B --> C[Azure Data Factory]
    C --> D[Azure SQL Database]
    D --> E[Cleaning and analysis in Python]
    E --> F[Charts]
    E --> G[Tableau dashboard]
```

## Data quality

| Step | Rows |
|---|---|
| Loaded from 15 database tables | 18,162,847 |
| After removing missing values | 18,161,234 |
| After removing duplicates | 1,570,721 |
| After removing faulty readings and incomplete months | 1,558,240 |

- **Duplicates:** the database holds every reading 11 to 14 times.
- **Faulty readings:** some values are zero or far too high. For example, one reading for France shows 158,000 MW, while the hours before and after are below 50,000 MW.
- **Different time steps:** the countries report every 15, 30 or 60 minutes. Hourly means make them comparable.

## Files

| Path | Content |
|---|---|
| `notebooks/1_load_from_azure.ipynb` | Connects to Azure SQL, joins the 15 country tables and removes missing values |
| `notebooks/2_clean_and_analyse.ipynb` | Removes duplicates and faulty readings, and contains the full analysis |
| `data/population_2015_2020.csv` | Population per country |
| `results/` | Result tables |
| `images/` | Charts |

## Dashboard

[Tableau dashboard](https://public.tableau.com/views/EuropeanPowerConsumption/EUECOSmartAnIn-DepthDashboardAnalysisofPowerConsumptionPatterns) from February 2024. It uses the table with duplicates. This does not change the means per country, but the values in the chart of population and energy use are too high. The correct values are in Notebook 2.

## Limitations

- The data for Luxembourg has many gaps and zero values from late 2018 to early 2019.
- The yearly values of the United Kingdom fall by 8% from 2016 to 2017, and those of the Netherlands rise by 17% from 2015 to 2016. This may come from a change in the reporting.
- The April comparison is not corrected for the weather, so the lockdown is not the only possible reason for the change.
- The Azure database is not public. Notebook 1 shows the results of the run in February 2024. Notebook 2 was run in January 2027.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks
```

Notebook 1 needs the Azure SQL database, the Microsoft ODBC Driver 17 and the environment variables `AZURE_SQL_SERVER`, `AZURE_SQL_USER` and `AZURE_SQL_PASSWORD`. It creates `data/cleaned_data.csv` (1.2 GB) for Notebook 2. This file is too large for GitHub.

## Data

- Electricity load: public data for 15 countries, January 2015 to August 2020. Countries, period and structure match the dataset [Western Europe Power Consumption](https://www.kaggle.com/francoisraucent/western-europe-power-consumption) on Kaggle, which is based on the [ENTSO-E Transparency Platform](https://transparency.entsoe.eu).
- Population: yearly population per country, 2015 to 2020.

## Team

Team project by four students for Big Data in the Cloud, Lucerne University of Applied Sciences and Arts (HSLU), February 2024: Maha Hazime-Zayour, Matthias De Paolis, Rebecca Gergess and Tejesh Reddy Koki.

Maha Hazime-Zayour's part: data cleaning and analysis in Python, and the Tableau dashboard. The Azure pipeline is the work of the team.
