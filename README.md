# E-Commerce SQL Data Analytics

AI-assisted learning portfolio project using MySQL 8 to analyze Brazilian marketplace orders, sales, customer retention and logistics.

## Source
Olist & Sionek (2018), [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), DOI 10.34740/KAGGLE/DSV/195341, CC BY-NC-SA 4.0. Educational, noncommercial use. Raw data is not committed. Eight analytical tables are loaded; geolocation is excluded because state-level analysis does not need ZIP coordinates.

## Run
Download and extract the original CSV files into data/. Start MySQL 8 and create the schema:
```sh
mysql -u root -p < sql/01_schema.sql
pip install -r requirements.txt
export MYSQL_USER=root
# Set MYSQL_PASSWORD in your environment securely.
python scripts/load_data.py data
mysql -u root -p olist < sql/02_data_quality.sql
mysql -u root -p olist < sql/03_business_kpis.sql
mysql -u root -p olist < sql/04_sales_analysis.sql
mysql -u root -p olist < sql/05_customer_segmentation.sql
mysql -u root -p olist < sql/06_delivery_analysis.sql
python tests/validate.py
```
The loader replaces the eight tables' contents in a single transaction. Use a dedicated demo database. 

## Metric definitions
Delivered orders only for sales and repeat purchase metrics. Merchandise GMV is item price, excluding freight; payments are separate and may include freight. Neither is profit or Olist revenue. Preaggregate one-to-many tables before joining to prevent fan-out. Repeat customers use customer_unique_id. RFM uses the day after the last delivered purchase as reference, with relative quintiles and deterministic tie-breaking. Delivery delay compares calendar dates, not midnight timestamps. Reviews are averaged per order before analysis. Partial months and observational associations require caution.

## Results
[![CI](https://github.com/matheus-martinez-oliveira/sql-data-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/matheus-martinez-oliveira/sql-data-analytics/actions/workflows/ci.yml)

[Verified CI run](https://github.com/matheus-martinez-oliveira/sql-data-analytics/actions/runs/49046505965): eight tables loaded, integrity checks passed and all analytical queries executed. [Download TSV results](https://github.com/matheus-martinez-oliveira/sql-data-analytics/actions/runs/49046505965/artifacts/16647895224) (retention and sign-in apply). No real credentials are committed.

| KPI | Result |
|---|---:|
| All orders | 99,441 |
| Delivered orders | 96,478 |
| Unique delivered-order customers | 93,358 |
| Merchandise GMV | BRL 13,221,498.11 |
| Freight | BRL 2,198,275.64 |
| Payments | BRL 15,422,461.77 |
| Average merchandise GMV per order | BRL 137.04 |
| Repeat customers | 2,801 (3.00%) |
| Late deliveries among dated delivered orders | 6,534 / 96,470 (6.77%) |

## Business insights

- November 2017 reached BRL 987,765.37 in merchandise GMV, 52.37% above October. Investigate promotional timing; the data do not establish causation.
- São Paulo generated BRL 5,067,633.16 (38.3% of GMV). Health and beauty led categories at BRL 1,233,131.72.
- Only 3% of identified customers purchased more than once in the observed window. Test retention initiatives; this is not a lifetime churn rate.
- Late orders averaged 2.27/5 in reviews versus 4.29/5 for on-time orders. Low review shares were 62.36% versus 9.23% among reviewed orders. Prioritize logistics investigation; association is not causation.
- Monthly and state GMV totals independently reconcile to the KPI in the run logs. There were 610 products without category and no missing order customers or orphan items.

## Additional limitations

LAG retrieves the preceding observed month; growth is now reported only for consecutive calendar months. Early sparse months should not be interpreted as normal growth. RFM quintiles split tied frequencies using customer ID, so scores are relative buckets, not evidence of distinct purchase behavior. Eight delivered orders lack dates required for delay analysis. Payments and item GMV plus freight need not match. CI validates selected counts and integrity, not every business assumption. Results are historical and not current market estimates.

## Visualizations

Static SVG charts generated from the [verified corrected run](https://github.com/matheus-martinez-oliveira/sql-data-analytics/actions/runs/49047051068). Monthly chart covers January 2017–August 2018, excluding sparse 2016 observations.

![monthly-gmv](docs/charts/monthly-gmv.svg)

![top-categories](docs/charts/top-categories.svg)

![top-states](docs/charts/top-states.svg)

![delivery-reviews](docs/charts/delivery-reviews.svg)
