# Data Sources

## Primary Dataset

### Inside Airbnb — Austin, TX
Source: <https://insideairbnb.com/get-the-data/>

Public datasets scraped from Airbnb listings. Most recent Austin snapshot: November 2025.

| File | Description | Use |
|------|-------------|-----|
| `listings.csv.gz` | Detailed listings (75+ columns): price, location, host info, review scores, amenities, availability windows | Primary modeling dataset |
| `reviews.csv.gz` | Full review text (6 columns): listing_id, date, reviewer_id, reviewer_name, **comments** | Sentiment analysis (VADER) |
| `calendar.csv.gz` | Daily availability and pricing per listing | Occupancy proxy / availability analysis |
| `neighbourhoods.csv` | Neighbourhood names for geo filtering | Mapping / grouping |
| `neighbourhoods.geojson` | Neighbourhood boundary polygons | Geographic visualizations |

**Note:** Use the `.csv.gz` (detailed) files, NOT the plain `.csv` (summary) files. The summary reviews file has no review text, and the summary listings file has only ~18 columns vs. 75+.

**Austin stats:** ~13,415 listings | ~10,684 entire homes | ~2,224 private rooms

---

## Supplemental / Contextual Data

### US Bureau of Labor Statistics (BLS)
Source: <https://www.bls.gov/>

Local economic indicators for Austin metro area. City-level data — same value for all listings, so used for presentation context, not as model features.

- Employment / unemployment rates
- Consumer Price Index (CPI)
- Median income

### Airbnb Investor Relations
Source: <https://investors.airbnb.com/>

Company financial statements and earnings reports. Used for business context in the presentation (platform-level revenue growth vs. individual host struggles).

- Quarterly earnings (Q2 2025: $3.1B revenue, 13% YoY)
- Nights booked trends
- National occupancy benchmarks

---

## Key Research References

### Industry Reports
- [AirDNA 2026 STR Outlook](https://www.airdna.co/outlook-report) — Supply growing 4.6% vs demand slightly slower; occupancy trends by market
- [AirDNA Growth Trends](https://www.airdna.co/blog/airbnb-growth-trends) — 6 Airbnb growth trends fueling the U.S. STR market
- [New Silver: The Airbnb Collapse](https://newsilver.com/the-lender/airbnb-collapse/) — Austin revenue per listing dropped ~50% (May 2022 to May 2023)
- [Engine: Airbnb vs Hotels 2025](https://engine.com/travel-trends-tech/the-2025-hospitality-showdown-a-data-driven-analysis-of-airbnbs-momentum-vs-the-hotel-sectors-resilience) — Price-value comparison data
- [iGMS: Navigating the Airbnb Bust](https://www.igms.com/airbnb-bust/) — Saturation indicators across U.S. markets

### Regulatory Context
- [Awning: STR Laws 2025](https://awning.com/post/short-term-rental-laws-in-2025-what-property-managers-need-to-know) — Austin 2025 ordinance details
- [Avalara: 2024 STR Regulation Highlights](https://www.avalara.com/mylodgetax/en/blog/2025/1/2024-short-term-rental-industry-highlights-regulation-ramps-up.html) — National regulatory landscape

### Published ML Research on Airbnb Data
- [Predicting US Airbnb Listing Prices (HBEM)](https://drpress.org/ojs/index.php/HBEM/article/view/16483) — XGBoost outperforms LR and RF
- [LDA + MESF-XGBoost (ScienceDirect)](https://www.sciencedirect.com/science/article/pii/S2666827021001043) — Spatial filtering + topic modeling composite model
- [Sustainable Price Prediction with Sentiment (MDPI)](https://www.mdpi.com/2071-1050/15/17/13159) — Sentiment features improve price prediction
- [Spatial Analysis of Airbnb: Methods Review (SCIRP)](https://www.scirp.org/journal/paperinformation?paperid=149483) — GWR, Moran's I, spatial clustering approaches
- [Airbnb Supply Segmentation (Airbnb Tech Blog)](https://medium.com/airbnb-engineering/from-data-to-insights-segmenting-airbnbs-supply-c88aa2bb9399) — Airbnb's internal clustering approach
- [Clustering Airbnb in Istanbul (Springer)](https://link.springer.com/chapter/10.1007/978-3-031-39777-6_24) — K-Means on listing characteristics
- [Airbnb Pricing: AI vs Traditional (Springer)](https://link.springer.com/article/10.1007/s10287-024-00511-4) — Comparative model analysis
- [Sentiment + ML for Airbnb Pricing (arXiv)](https://arxiv.org/abs/1907.12665) — Combining NLP with regression
- [Seattle Pricing Case Study (Preprints.org)](https://www.preprints.org/manuscript/202510.0449) — RF achieved R-squared ~0.73
