# Formula 1 Driver & Constructor Performance Analysis

## Project Overview

An interactive Power BI dashboard analysing historical Formula 1 driver and constructor performance using race results.

The project explores race wins, podiums, championship points, finishing positions and performance trends across seasons.

## Objectives

- Analyse historical driver performance.
- Compare constructor performance.
- Identify drivers with the most race wins.
- Understand points distribution across seasons.
- Build interactive dashboards using Power BI.

## Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Data Modelling
- CSV Dataset

## Dashboard Pages

### 1. Overview
- Total race entries, wins, podiums and points.
- Top 10 drivers by race wins.
- Top 10 constructors by championship points.
- Historical points trends by season.

### 2. Driver Analysis
- Driver selection and performance KPIs.
- Career points by season.
- Wins versus podiums.
- Average finishing position by season.

### 3. Constructor Analysis
- Constructor performance KPIs.
- Constructor points by season.
- Wins versus podiums.

## Data Model

The project uses four main tables:

- Results — Fact table
- Drivers — Dimension table
- Races — Dimension table
- Constructors — Dimension table

Relationships are established using driver ID, race ID and constructor ID.

## Key Measures

- Total Points
- Total Wins
- Total Podiums
- Total Race Entries
- Average Finishing Position
- Average Grid Position
- Points Per Race
- Driver Win Rate
- Podium Rate

## Screenshots

### Overview
![Overview](screenshots/overview.png)

### Driver Analysis
![Driver Analysis](screenshots/driver_analysis.png)

### Constructor Analysis
![Constructor Analysis](screenshots/constructor_analysis.png)

## Important Analytical Note

Formula 1 has changed its championship points system over time. Therefore, historical points comparisons should be interpreted in the context of the scoring rules applicable to each season.

## Dataset

Historical Formula 1 data sourced from [TracingInsights/RaceData](https://github.com/TracingInsights/RaceData).

Please check the dataset's current licence and attribution requirements before redistributing the data.

## Author

Created as a personal Power BI and data analytics project.




## Data Attribution & Licence

Data source: [TracingInsights/RaceData](https://github.com/TracingInsights/RaceData), originally sourced from the jolpica-f1 project.

The dataset is licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.

This project is intended for educational and non-commercial purposes. Data attribution is provided to the original sources.
