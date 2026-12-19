# Gode Zone Water Dashboard: Drought, Flood & Evapotranspiration (2021–2025)

I built this project to understand five years of water availability, drought, and flood risk (2021–2025) in the Shabelle (Gode) Zone of Ethiopia's Somali Region. Using the Google Earth Engine Python API and R, the pipeline tracks how much rain falls, how much water runs off the land, and how much water crops need. The goal is to provide clear, practical numbers that help with local irrigation planning and early flood or drought warnings.

## Study Area
* Country: Ethiopia
* Region: Somali Region
* Zone: Shabelle (Gode)
* Total Area: ~34,005 km²
* Time Period: 2021–2025 (compared against a 30-year historical baseline from 1991–2020)

## Data and Methods
I extracted and processed all satellite and climate data directly inside Google Earth Engine:

* Drought (SPI-3): I calculated the 3-month Standardized Precipitation Index using CHIRPS daily rainfall data. By comparing 2021–2025 against the 1991–2020 baseline, this shows when dry spells started, how severe they became, and when the region recovered.
* Flood and Surface Runoff (SCS-CN): I estimated monthly surface runoff using the SCS Curve Number method, combining CHIRPS daily rainfall with 10-meter ESA WorldCover land cover maps to see how different soils and surfaces respond to heavy rain.
* Crop Water Demand (ET₀): I calculated reference evapotranspiration using the FAO-56 Penman-Monteith equation and ERA5-Land climate data (temperature, wind speed, solar radiation, and humidity).

## How It Works
1. Pull daily rainfall, land cover, and climate data for the Gode Zone boundary in Python using Google Earth Engine.
2. Group the daily numbers into monthly totals so seasonal patterns are easy to read.
3. Run the hydrological formulas (SPI-3 for drought, SCS-CN for runoff, and Penman-Monteith for crop water demand).
4. Save the clean monthly numbers as CSV files and create the final charts in R.

## Key Results
![Gode Dashboard](Gode_Final_Combination_Dashboard.png)

This chart puts the whole water story of Gode Zone into one view from 2021 to 2025. The bars show monthly rainfall and flood runoff, the line tracks crop water demand (ET₀), and the drought index (SPI-3) highlights dry versus wet periods.

## Files in This Repository
* Gode_Irrigation_Analysis.ipynb: The Python notebook that connects to Google Earth Engine, pulls the satellite data, and runs the water formulas.
* Gode_Analysis_Charts.R: The R script that reads the exported data and builds the visual charts.
* Gode_Monthly_*.csv: Clean monthly tables for rainfall, flood runoff, and evapotranspiration.
* *.png: Saved images of the drought, flood, ET₀, and combined dashboard charts.

## Author
Zedagim Tesfaye Tantu
Water Resources and Irrigation Engineer
Jigjiga, Ethiopia | zedagim100@gmail.com
