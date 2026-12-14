# Sellout 2025 Sales Dashboard | AI-Assisted Data Cleaning & Automation

An end-to-end sales analysis of a full year of retail electronics sell-out data (666,760 sale lines), where the data cleaning, quality checks and dashboard build were automated with an AI assistant (Claude) instead of done by hand.

## Project Overview

Raw sell-out data is messy: returns are mixed in with sales, months can be duplicated, and hundreds of thousands of rows are too many to check by eye. This project shows how AI-assisted automation can turn that raw file into a clean, trustworthy, interactive dashboard.

**Dataset:** Sellout 2025, a practice dataset of retail electronics sales in SAR: 666,760 sale lines across 12 months, 46 brands and 8 product families. Brand names are anonymised.

## Dashboard Preview

![Sellout 2025 Sales Dashboard](dashboard-preview.jpg)

## Headline Numbers

| Metric | Value |
|---|---|
| Total sales | 1.58B SAR |
| Units sold | 800K |
| Estimated profit | 221.3M SAR |
| Average price per unit | 1,973 SAR |
| Peak month | May (223.4M SAR) |
| Top brand share | 28% |
| Top product family | Television (38% of sales) |

## What I Did

### 1. Automated data cleaning
- Cleaned and prepared all **666,760** sale lines with an AI-assisted workflow
- Kept **returns** (negative quantities) in the data, so every figure is **net sales**
- Summarized the cleaned data by month, brand, product family, item, region and store type

### 2. Automated data quality checks
- Built checks that compare each month with the others before anything is reported
- The checks found that **July looks like an exact copy of June**, a duplicated month that would have inflated the yearly totals
- The dashboard flags July and lets the user include or exclude it with one click

### 3. Interactive KPI dashboard
- **KPI cards:** total sales, units sold, estimated profit and average price per unit, each with a monthly sparkline and month-over-month change
- **Sales by month:** trend line with the best and worst month highlighted
- **Top brands**, **sales by region** and **sales by store type**
- **Product mix by month:** shows AC sales growing in the hot months while TV leads the rest of the year
- **Best- and lowest-selling items** tables
- **Filters** for month, brand, region, store type and product family, plus a switch between sales, units and estimated profit

## Key Insights
- **May** is the peak month at 223.4M SAR
- **Television** (38%) and **air conditioners** (24%) together make up almost two-thirds of sales
- The top brand alone takes **28%** of sales
- Product mix is strongly **seasonal**: air conditioners rise in the summer months, televisions lead the rest of the year
- Catching the duplicated July early kept the yearly totals and the month-over-month changes accurate

## Notes on the Numbers
- All sales are in **SAR** and net of returns
- **Estimated profit** = sales × a practice margin per product family (TV 10%, AC 18%, audio/video 25%, dishwasher 17%, others 15%). It is an estimate, not real profit
- **Average price** = sales ÷ units

## Tools & Techniques
- **Python** and **Excel** for data preparation and analysis
- **Claude (AI assistant)** for automated data cleaning, quality checks and dashboard generation
- **Data cleaning:** handling returns, aggregating 666K+ rows, detecting duplicated periods
- **Dashboard design:** KPI cards, trend and stacked charts, ranked bars, cross-filtering

## Why It Matters
Manual cleaning of a file this size takes days and is easy to get wrong. With AI-assisted automation, the cleaning, the checks and the dashboard were automated end to end, and the checks caught an error (the duplicated month) that manual work could easily miss.

## Connect
Built by **Hadia Ahad** | Data Analyst
- LinkedIn: [linkedin.com/in/hadia-ahad](https://www.linkedin.com/in/hadia-ahad)
- GitHub: [github.com/Hadia3112](https://github.com/Hadia3112)
