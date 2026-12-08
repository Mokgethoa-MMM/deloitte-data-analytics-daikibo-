# Deloitte Data Analytics - Daikibo Factory Downtime

## Client
Daikibo - Manufacturer with 4 factories, 9 machine types per factory.

## Task
Daikibo wanted to understand machine downtime to improve efficiency and reduce costs.

Questions:
1. In which location did machines break the most?
2. What are the machines that broke most often in that location?

## Data
Telemetry data from May 2021, recorded every 10 minutes for every machine.
Source: Deloitte Data Analytics Job Simulation (Forage)

## Method
- Imported JSON telemetry data into Tableau
- Created a calculated field `Unhealthy` = 10 minutes for every unhealthy status
- Built two bar charts:
    - Down Time per Factory
    - Down Time per Device Type
- Built a Dashboard with a filter - clicking a Factory filters Device Type

## Dashboard
![Daikibo Downtime Dashboard](daikibo%20Downtime%20dashboard.jpeg)

## Tools Used
- Tableau Public
- Data visualisation / Dashboarding

## Key Insight
The factory with the highest downtime was identified from the dashboard, and the device types driving that downtime were analysed to prioritise maintenance.
