# Association of Extreme Risk Protection Orders with Firearm Homicide Rates among Men and Women

## Overview

This study examines the association between Extreme Risk Protection Order (ERPO) laws and firearm homicide rates among men and women in the United States.

We applied the Augmented Synthetic Control Method (ASCM) to 18 jurisdictions that implemented ERPO laws, using 31 untreated jurisdictions as the donor pool. The analyses were conducted separately for the overall population, men, and women.

## Dataset

Annual firearm homicide data from 1999 to 2023 were obtained from the National Center for Health Statistics (NCHS). Firearm homicides were identified using ICD-10 codes X93–X95. Annual firearm homicide rates were calculated per 100,000 population for each jurisdiction and population group. Demographic and socioeconomic variables were included as covariates.

## Methods

- Augmented Synthetic Control Method (ASCM)
- Conformal inference
- In-space permutation tests
- Jackknife+ inference
- Leave-one-out sensitivity analysis
- Benjamini–Hochberg correction for multiple testing

## Implementation

The analyses were conducted in R using the `augsynth` package. This repository contains the R Markdown files used to conduct the statistical analyses and generate the results.

## Research Lab

**People Interfaces and Data (PID) Lab**  
New Jersey Institute of Technology (NJIT)
