# San Francisco Airbnb: Where Should a New Host Start?

![Dashboard](sf_dashboard.png)

## Business question
Which San Francisco neighbourhoods and listing types earn the most on Airbnb, and what should a new host aim for?

## Data
- **Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), San Francisco detailed listings, snapshot of 14 September 2026 (7,405 listings, 90 columns)
- **Revenue:** Inside Airbnb's estimated yearly revenue per listing. I checked that for every active listing it equals the nightly price multiplied by estimated nights booked. Estimated nights reach a maximum of 255, so the estimate appears to be capped (see Inside Airbnb's data assumptions page).
- Please check Inside Airbnb's site for its data terms.

## Cleaning steps (Python, pandas, in Google Colab)
1. Converted `price` from text ("$195.50") to a number.
2. Removed 1,714 listings with no price (7,405 to 5,691).
3. Dropped two completely empty columns (`bathrooms`, `instant_bookable`).
4. Removed 175 more listings: prices of $5,000 or more (placeholders or errors; five listings priced $10,000 to $99,999 had $0 revenue) and hotel rooms (median estimated revenue was $0).
5. Final dataset: **5,516 listings**.
6. Defined an **active listing** as estimated yearly revenue above $0: **3,843 of 5,516 (69.7%)**.
7. Used **medians**, not averages, because revenue is very uneven (a few listings earn far more than the rest).
8. Neighbourhood results include only neighbourhoods with at least 30 entire homes (28 neighbourhoods).
9. Ran SQL queries (SQLite, inside Python) for the room type and neighbourhood summaries.

## Results

**Neighbourhoods (entire homes, active listings only)**

| Neighbourhood | Entire homes | % earning revenue | Median yearly revenue |
|---|---|---|---|
| Parkside | 74 | 86% | $70,380 |
| Castro/Upper Market | 152 | 84% | $66,044 |
| Outer Mission | 64 | 84% | $63,740 |
| Marina | 93 | 75% | $60,742 |
| Outer Sunset | 164 | 82% | $59,175 |
| ... | | | |
| North Beach | 132 | 44% | $34,749 |
| Nob Hill | 125 | 59% | $26,442 |
| Chinatown | 52 | 44% | $24,551 |
| Financial District | 90 | 29% | $23,636 |
| Downtown/Civic Center | 366 | 47% | $12,558 |

Across all entire homes, including inactive ones, the median in Downtown/Civic Center, Financial District, Chinatown and North Beach is $0, because over half of their entire homes earned nothing.

**Room type**
- Entire homes: 3,220 listings, 72.1% earning revenue, average price $479 a night
- Private rooms: 2,273 listings, 66.2% earning revenue, average price $337 a night
- Shared rooms: only 23 listings, too few for conclusions

**Superhosts (active listings):** median $43,223 (2,295 listings) vs $22,912 for other hosts (1,548 listings).

**Bedrooms (active entire homes):**

| Bedrooms | Listings | Median yearly revenue |
|---|---|---|
| Studio | 252 | $28,451 |
| 1 | 1,007 | $40,075 |
| 2 | 597 | $53,678 |
| 3 | 322 | $71,424 |
| 4 | 106 | $73,954 |

Homes with 5 or more bedrooms are left out because each group has fewer than 30 listings.

## Recommendation
Target a 2-3 bedroom entire home in Parkside, Castro/Upper Market, Outer Mission or Outer Sunset (median about $59K-$70K a year; 82%-86% of entire homes there earned revenue). Treat Downtown/Civic Center, Financial District, Chinatown and North Beach with caution: only 29%-47% of entire homes there earned revenue.

## Limits
- Revenue is **estimated** (price x modelled nights booked), not actual earnings.
- There is **no cost data** (rent, mortgage, cleaning, fees), so results are revenues, not profits.
- One snapshot (14 Sep 2026), so seasonality and trends are not captured.
- Neighbourhood and bedroom results were analysed separately. I did not check bedroom counts inside each neighbourhood.
- Superhosts earn more, but the badge may reflect strong performance rather than cause it.
- Local short-term rental rules were not analysed and may explain weak areas.
- Marina has a high median ($60,742) but only 75% of its entire homes earned revenue, so I left it out of the recommendation.

## Next steps
- Add property prices to estimate gross yield by neighbourhood
- Compare several snapshots to see seasonality
- Check current San Francisco short-term rental rules
- Analyse bedroom counts within each neighbourhood

## Tools
Python (pandas, sqlite3), SQL, Power BI, Google Colab

## Files
- `SF_Airbnb_Analysis.ipynb`: Python and SQL analysis with results
- `sf_airbnb_clean.csv`: cleaned listings (5,516 rows)
- `sf_neighbourhood_summary.csv`: neighbourhood summary used in the dashboard
- `sf_airbnb_dashboard.pbix`: Power BI dashboard (open with the free Power BI Desktop)
- `sf_dashboard.png`: dashboard picture
