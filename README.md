# Asthma and Environmental Risk Factors in Bay Area Communities - Interactive Flexdashboard

**Author:** Ruby Yun
**Course:** UC Berkeley Data Visualization for Public Health
**Author:** Ruby Yun
**Date:** December 2026

## Research focus

This dashboard examines the association between environmental risk factors and asthma in Bay Area communities, with asthma as the health outcome and PM2.5, lead, and housing burden as the risk factors of interest.

## Data

Source: CalEnviroScreen (CES) 4.0, calenvironment.xlsx, from the Office of Environmental Health Hazards Assessment (OEHHA), California EPA.
Coverage: 1,581 census tracts across nine Bay Area counties: Alameda, Contra Costa, Marin, Napa, San Francisco, San Mateo, Santa Clara, Solano, and Sonoma.
Variables used: total population, county, PM2.5 and PM2.5 percentile, lead and lead percentile, asthma and asthma percentile, housing burden and housing burden percentile. Total population data are from 2019.

## What the dashboard shows

**Graph 1 — Total Population in Bay Area Counties, 2019:** Santa Clara had the largest population, followed by Alameda. Napa had the smallest, followed by Marin and Solano.

![Dashboard overview1](Graph1.png)

**Graph 2 — PM2.5 and Asthma by County:** County-mean PM2.5 percentile compared with mean asthma ED visit rate. There was no clear county-level association between PM2.5 percentile and asthma. Solano had the highest mean asthma ED visit rate (106.0), although its mean PM2.5 percentile was only 25.6. Alameda had the second-highest mean asthma rate (69.6).

![Dashboard overview2](Graph2.png)

**Graph 3 — Lead and Asthma by Housing Burden:** Tract-level lead percentile compared with asthma ED visit rate, split into Low and High housing burden panels (split at the median housing burden percentile). At higher lead percentiles, asthma tended to be higher in tracts with high housing burden. A Top 10 tracts table summarises the highest lead and asthma tracts in each housing burden group.

![Dashboard overview3](Graph3.png)

## Methods

Cleaned the CES 4.0 data in R with dplyr and janitor, filtering to the nine Bay Area counties and selecting 10 variables.
Aggregated tract-level data to county means for Graph 2, and split housing burden at its median for Graph 3.
Built the interactive dashboard with flexdashboard and native plotly (plot_ly and subplot), with summary tables built with gt.

## Limitations

These are tract- and county-level correlations, not individual-level effects. County means hide variation within counties.
Lead percentile is a housing-based risk score, not a measured lead exposure.
Asthma ED visit rates reflect emergency care use, not asthma prevalence.
This dashboard cannot show causation, and it does not account for other risk factors such as ozone, neighborhood conditions, or healthcare accessibility.
