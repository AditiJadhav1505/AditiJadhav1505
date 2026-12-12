# StreamFlix — Content Analytics

## Project overview
StreamFlix is a subscription video-on-demand analytics project. The analysis is intended to help management understand content performance, viewing behaviour, subscriber engagement, churn, and content investment.

## Business questions
- Which genres and titles generate the most watch time?
- Which subscriber segments, plans, and regions are most engaged and valuable?
- What subscriber characteristics are associated with churn?
- Are there seasonal viewing patterns?
- Which countries and languages are important growth markets?
- Is content investment aligned with viewing performance?

## Dataset described in the project brief
The project brief describes six CSV tables, approximately 979,000 records in total:
- `subscribers.csv`
- `titles.csv`
- `watch_history.csv`
- `ratings.csv`
- `reviews.csv`
- `watchlist.csv`

It also references a `schema_and_sql.sql` file containing table definitions and analytical queries. The brief describes viewing history from 2017 to June 2026 and subscriber signups from 2016 onward.

## Tools and techniques
Python, Pandas, NumPy, Matplotlib, Seaborn, SQL, Power BI, and Microsoft Excel. Planned analysis includes data cleaning, exploratory analysis, KPI calculation, segmentation, and dashboard reporting.

## KPIs listed in the project portfolio
- Watch hours
- Churn rate
- Completion rate
- Average revenue per user (ARPU)
- Watchlist conversion

## Repository contents
This README documents the project scope and portfolio claims from the project brief and resume. The actual notebooks/scripts, SQL files, source datasets, and Power BI/Excel dashboard exports have not yet been added to this repository. Add the original project artifacts before presenting this as a reproducible code portfolio.

## Suggested structure for the next upload
```text
StreamFlix-Content-Analytics/
├── README.md
├── data/                 # Add only data you are permitted to share
├── notebooks/
├── sql/
├── reports/
└── dashboard/
```
