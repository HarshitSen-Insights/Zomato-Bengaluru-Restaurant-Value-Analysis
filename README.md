<<<<<<< HEAD
# Bengaluru Restaurant Value Analysis

An Excel portfolio project exploring restaurant formats, customer ratings, online ordering, and price bands in Bengaluru. The workbook brings together source data, pivot-style summaries, charts, and an executive dashboard to turn restaurant listings into practical business observations.

## Executive question

**Which restaurant formats dominate the market, and what do ratings suggest about online ordering and price points?**

## What the dashboard shows

- **Restaurant format mix:** Quick Bites is the largest format, with 4,272 listings (40.1%). The ten most common formats account for 93.5% of records with a restaurant type.
- **Online ordering and ratings:** Restaurants marked as offering online ordering average 3.72, versus 3.66 for those without it—a 0.06-point difference. The comparison is descriptive and does not show that online ordering causes higher ratings.
- **Cost and ratings:** The ₹1,500–₹1,999 cost-for-two band averages 4.18 across 1,753 listings. A higher average appears in the ₹3,500–₹3,999 band (4.32), but it has only 26 listings, so it is a less reliable comparison.
- **Locality variation:** Average ratings range from 3.16 in Old Madras Road to 4.16 in Lavelle Road. Review counts and other factors should be checked before drawing operational conclusions.

## Workbook contents

- **Executive Dashboard** — KPI cards, two charts, business findings, recommendations, and data notes.
- **Analysis sheet** — summary tables that feed the dashboard.
- **Zomato_Raw_Data** — raw source data.
- **Clean data table** — cleaned restaurant records.

The dashboard KPI cards and chart-source tables use formulas linked to the Analysis sheet. Refresh the source summaries before reusing the dashboard after changing data.

## Data and approach

The workbook includes 51,718 raw rows and 51,592 cleaned rows. Analysis uses restaurant-format counts, average ratings by online-order status, average ratings by cost-for-two band, and average ratings by locality. The workbook does not specify the data collection period, so no time-based trend or month-over-month growth is claimed.

Restaurant-format counts are based on restaurant-name records in the summary. Some records have no restaurant type; the dashboard notes 65 blank-type records. The top-ten percentage is a share of counted restaurant-type records, not the number 935.

## Limitations

=======
Bengaluru Restaurant Value Analysis
An Excel portfolio project exploring restaurant formats, customer ratings, online ordering, and price bands in Bengaluru. The workbook brings together source data, pivot-style summaries, charts, and an executive dashboard to turn restaurant listings into practical business observations.
Executive question
Which restaurant formats dominate the market, and what do ratings suggest about online ordering and price points?
What the dashboard shows
- Restaurant format mix: Quick Bites is the largest format, with 4,272 listings (40.1%). The ten most common formats account for 93.5% of records with a restaurant type.
- Online ordering and ratings: Restaurants marked as offering online ordering average 3.72, versus 3.66 for those without it—a 0.06-point difference. The comparison is descriptive and does not show that online ordering causes higher ratings.
- Cost and ratings: The ₹1,500–₹1,999 cost-for-two band averages 4.18 across 1,753 listings. A higher average appears in the ₹3,500–₹3,999 band (4.32), but it has only 26 listings, so it is a less reliable comparison.
- Locality variation: Average ratings range from 3.16 in Old Madras Road to 4.16 in Lavelle Road. Review counts and other factors should be checked before drawing operational conclusions.
Workbook contents
- Executive Dashboard — KPI cards, two charts, business findings, recommendations, and data notes.
- Analysis sheet — summary tables that feed the dashboard.
- Zomato_Raw_Data — raw source data.
- Clean data table — cleaned restaurant records.
The dashboard KPI cards and chart-source tables use formulas linked to the Analysis sheet. Refresh the source summaries before reusing the dashboard after changing data.
Data and approach
The workbook includes 51,718 raw rows and 51,592 cleaned rows. Analysis uses restaurant-format counts, average ratings by online-order status, average ratings by cost-for-two band, and average ratings by locality. The workbook does not specify the data collection period, so no time-based trend or month-over-month growth is claimed.

Restaurant-format counts are based on restaurant-name records in the summary. Some records have no restaurant type; the dashboard notes 65 blank-type records. The top-ten percentage is a share of counted restaurant-type records, not the number 935.
Limitations
>>>>>>> 4d39d15556ea6fcb9817becf7cd22861e576c9e8
- The findings describe patterns in the available workbook; they are not causal results.
- Averages can hide variation and may be affected by different listing or review counts.
- The cost sweet spot is a candidate for further investigation, not a proven value recommendation.
- No collection dates or time series are provided in the summary.
<<<<<<< HEAD

## Suggested next steps

=======
Suggested next steps
>>>>>>> 4d39d15556ea6fcb9817becf7cd22861e576c9e8
1. Compare ordering status within similar cuisines, localities, and price bands.
2. Review rating distributions and review counts, especially for high-cost bands.
3. Validate type labels and investigate records with blank type values.
4. Add a source date or period before making trend claims.
