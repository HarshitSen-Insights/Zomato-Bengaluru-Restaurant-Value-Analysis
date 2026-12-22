# Bengaluru Restaurant Value Analysis

## Project Overview

This project uses Microsoft Excel to analyse restaurant data from Bengaluru. The aim is to understand popular restaurant types, customer ratings, online ordering trends, and restaurant pricing.

I cleaned and organised the data, created summary tables and charts, and built an Executive Dashboard to present useful business insights.

## Executive Dashboard

![Bengaluru Restaurant Analysis Dashboard](Executive-Dashboard.png)

## Project Files

- [Download Data Analysis PDF](analysis-sheet.pdf)
- [Download Excel Workbook](zomato-bengaluru-restaurant-value-analysis.xlsx)

## Main Business Question

**Which restaurant types are most common, and how are restaurant ratings related to online ordering and pricing?**

## Key Findings

### 1. Restaurant Type Analysis
- Quick Bites is the most common restaurant type, with 4,272 listings (40.1%).
- The top 10 restaurant types make up 93.5% of all records that have a restaurant type.
- This shows that a large share of the market is covered by a few popular restaurant types.

### 2. Online Ordering and Ratings
- Restaurants offering online ordering have an average rating of 3.72.
- Restaurants without online ordering have an average rating of 3.66.
- The difference is only 0.06 points.

This shows a small difference in average ratings. However, it does not prove that online ordering leads to better ratings.

### 3. Cost and Ratings
- Restaurants in the ₹1,500–₹1,999 price range have an average rating of 4.18 across 1,753 listings.
- The ₹3,500–₹3,999 price range has a higher average rating of 4.32, but it contains only 26 listings.

The smaller number of listings means that the higher rating should be treated carefully.

### 4. Restaurant Ratings by Location
- Lavelle Road has the highest average rating at 4.16.
- Old Madras Road has the lowest average rating at 3.16.

Restaurant counts and review numbers should also be considered before making business decisions based on these ratings.

## Workbook Contents

My Excel workbook contains four main sheets:

- **Executive Dashboard:** Shows key figures, charts, business findings, recommendations, and data notes.
- **Analysis sheet:** Contains summary tables used to create the dashboard.
- **Zomato_Raw_Data:** Contains the original restaurant data.
- **Clean data table:** Contains the cleaned and organised data.

The dashboard uses formulas linked to the Analysis sheet. If the source data changes, the summaries should be refreshed and checked.

## Data Cleaning and Analysis

The project started with 51,718 rows of raw data and was reduced to 51,592 rows of cleaned data.

The main tasks included:
- Removing duplicate restaurant names.
- Identifying and handling missing values.
- Cleaning inconsistent data.
- Preparing data for analysis.
- Creating summary tables using PivotTables.
- Comparing average ratings across restaurant types, locations, online ordering, and price ranges.

The analysis does not include a collection date, so this project does not make claims about monthly or yearly trends.

Restaurant type analysis is based on records with restaurant names. Some records have missing restaurant types, and the dashboard identifies 65 blank-type records. The 93.5% figure represents the share of records covered by the top 10 types, not a count of 935 restaurants.

## Tools Used

- Microsoft Excel
- Power Query
- PivotTables
- Excel Charts
- Data Cleaning
- Data Analysis
- Dashboard Development

## Project Limitations

- The findings show patterns in the available data; they do not prove cause and effect.
- Average ratings do not tell the full story because the number of reviews and listings can vary.
- Higher-priced restaurants do not always have better ratings.
- The price range with the highest average rating has a small number of listings.
- The dataset does not provide a collection period for time-based analysis.

## Future Improvements

1. Compare online ordering within similar restaurant types, locations, and price ranges.
2. Study the number of reviews along with average ratings.
3. Check restaurant type labels and investigate missing values.
4. Add data collection dates to support future time-based analysis.

## Conclusion

This project helped me practise data cleaning, data analysis, PivotTables, and dashboard creation using Microsoft Excel.

It also helped me understand how raw restaurant data can be converted into useful information for business analysis and decision-making.
