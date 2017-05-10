The collection of datasets and scripts used in the analysis described in the paper:

## **Do Code Smells and Development Effort Walk Together?**

To run the scripts you must:

1. Install "R Language": https://www.r-project.org/
2. Install "R Studio": https://www.rstudio.com/

You must run the "run_me_first.R" script prior to others. It will install dependencies and instantiate the ECCOBA function.

ECCOBA is composed of two functions:

1. eccoba <- function(node, effort_data, smells_churn_data, minimal_timeframe, minimal_correlation)
2. eccoba.caller <- function(effort_data, smells_churn_data, minimal_timeframe = 10, minimal_correlation = 0.75)

Call "eccoba.caller" function to initiate a recursive analysis of effort x smells datasets.

Effort X Smells analysis routines can be found at *_effort_analysis.R, one to each analyzed software project:

1. dbfit -> dbfit_effort_analysis.R
2. google-guava -> gguava_effort_analysis.R
3. junit -> junit_effort_analysis.R
4. rxjava -> rxjava_effort_analysis.R
5. springboot -> springboot_effort_analysis.R



