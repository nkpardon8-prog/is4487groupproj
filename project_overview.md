# IS4487 Group Project: Airbnb Market Saturation in Austin, TX

## 1. Project Summary

Our team analyzed Airbnb market saturation in Austin, Texas to understand what makes a short-term rental listing successful when the market is flooded with competition. Using publicly available data from Inside Airbnb -- a dataset covering approximately 13,415 active Austin listings with over 75 measurable features per listing -- we built predictive models and performed text analysis on guest reviews to identify the factors that separate thriving listings from struggling ones.

The motivation behind this project is straightforward: the short-term rental market in Austin has grown rapidly over the past several years, and that growth has created real problems for individual hosts. While Airbnb as a platform continues to post record revenues, many hosts in saturated cities like Austin have seen their earnings drop significantly. This disconnect between platform-level success and host-level struggles raises an important question: in a crowded market, what actually predicts whether a listing will perform well?

To answer that question, we used three machine learning models -- K-Means clustering for market segmentation, Linear Regression as a simple baseline, and XGBoost as our primary prediction engine -- along with VADER sentiment analysis of guest review text. Together, these tools let us map Austin's rental landscape, identify natural market segments, and pinpoint the specific listing features that drive pricing power. Our goal is to provide Airbnb with actionable insight into what predicts listing success when supply outpaces demand.

---

## 2. The Business Problem

Market saturation occurs when the number of available listings in a market grows faster than the number of guests looking to book them. When too many hosts compete for the same pool of travelers, occupancy rates fall, prices get pushed down, and individual hosts earn less money -- even if the overall market is still growing.

This is exactly what has happened in the U.S. short-term rental market. As of June 2025, U.S. Airbnb listings reached 1.76 million, a 6.1% year-over-year increase. At the same time, national occupancy rates fell from 57% to roughly 50% in spring 2025. More listings, fewer bookings per listing.

Austin is one of the most visible examples of this trend. Revenue per listing in Austin dropped approximately 50% between May 2022 and May 2023. Hosts who were earning strong returns during the pandemic-era travel boom suddenly found themselves competing with thousands of new listings for a shrinking share of bookings.

Here is the paradox at the center of our project: Airbnb's platform revenue grew roughly 70% over a three-year period, but individual host revenues in saturated markets like Austin have collapsed. The company wins because it collects a fee on every booking across millions of listings worldwide. Individual hosts lose because they are competing locally against an ever-growing number of nearby properties. Understanding what separates successful listings from struggling ones in this environment is the core business question we set out to answer.

---

## 3. Our Data

### Primary Dataset: Inside Airbnb

- **Source:** [insideairbnb.com/get-the-data](https://insideairbnb.com/get-the-data/)
- **What it contains:** Public data scraped from Airbnb listing pages. The Austin snapshot (November 2025) includes two key files:
  - **listings.csv.gz** -- Detailed information on ~13,415 listings with 75+ columns, including price, geographic location (latitude/longitude), host details, review scores across multiple categories, amenities, and availability windows.
  - **reviews.csv.gz** -- Full text of guest reviews tied to each listing, including date, reviewer information, and the written comment. This is what we use for sentiment analysis.
- **Why we use it:** This is the most comprehensive publicly available dataset on Airbnb listings. It gives us the granularity needed to build predictive models at the individual listing level.
- **Citation:** Inside Airbnb. "Get the Data." Accessed 2026. https://insideairbnb.com/get-the-data/

### Industry Report: AirDNA 2026 STR Outlook

- **Source:** [airdna.co/outlook-report](https://www.airdna.co/outlook-report)
- **What it contains:** Industry-level analysis of short-term rental supply and demand trends across U.S. markets. Includes data on supply growth rates, occupancy trends, and revenue benchmarks.
- **Why we use it:** Provides the broader market context for our Austin-specific analysis. Helps us explain why saturation is happening and how Austin compares to national trends.
- **Citation:** AirDNA. "2026 U.S. Short-Term Rental Outlook Report." https://www.airdna.co/outlook-report

### Third-Party Analysis: New Silver

- **Source:** [newsilver.com/the-lender/airbnb-collapse](https://newsilver.com/the-lender/airbnb-collapse/)
- **What it contains:** Detailed analysis of the "Airbnb collapse" phenomenon with market-specific data, including the Austin revenue-per-listing decline figure we cite in our business problem section.
- **Why we use it:** Provides Austin-specific saturation statistics that contextualize our modeling results.
- **Citation:** New Silver. "The Airbnb Collapse: Everything You Need to Know in 2026." https://newsilver.com/the-lender/airbnb-collapse/

### Supplemental: U.S. Bureau of Labor Statistics

- **Source:** [bls.gov](https://www.bls.gov/)
- **What it contains:** Economic indicators for the Austin metro area, including employment rates, Consumer Price Index, and median income data.
- **Why we use it:** Provides economic context for the presentation. Since these are city-level numbers (the same value for every listing), they are not used as model features -- only as background information.
- **Citation:** U.S. Bureau of Labor Statistics. https://www.bls.gov/

### Supplemental: Airbnb Investor Relations

- **Source:** [investors.airbnb.com](https://investors.airbnb.com/)
- **What it contains:** Official Airbnb financial statements and earnings reports, including quarterly revenue figures and nights-booked trends.
- **Why we use it:** Illustrates the platform-level growth that contrasts with individual host revenue declines -- the core paradox of our business problem.
- **Citation:** Airbnb, Inc. "Investor Relations." https://investors.airbnb.com/

---

## 4. Our Approach

We used four analytical methods, each chosen to answer a different question about Austin's Airbnb market. Here is what each one does and why we chose it.

### K-Means Clustering -- "What does Austin's Airbnb market look like?"

K-Means is a technique that groups similar listings together based on their characteristics, without us telling it what the groups should be. Think of it like dumping a pile of listings on a table and asking the algorithm to sort them into natural categories based on similarities.

The result is a set of market segments -- for example, "budget listings in saturated downtown areas," "premium homes in less competitive neighborhoods," or "mid-range listings with high review scores." This gives us a map of the competitive landscape before we try to predict anything.

We chose K-Means because understanding the structure of the market is a necessary first step. You cannot give useful advice to hosts without first knowing what kinds of listings exist and how they compete with each other.

### Linear Regression -- "Can basic listing features predict price?"

Linear Regression is the simplest predictive model we use. It draws a straight-line relationship between listing features (like number of bedrooms, location, and review scores) and the listing price. It assumes that the effect of each feature on price is constant and additive -- for example, that each additional bedroom always adds the same dollar amount.

We included Linear Regression intentionally as a baseline. It serves as a benchmark to show that the relationship between listing features and price is not a simple straight line. When this model underperforms, it demonstrates why we need a more sophisticated approach.

The answer it provides: basic features alone, combined in a simple linear way, do not predict price very well in a saturated market. This sets up the case for our primary model.

### XGBoost with SHAP Explanations -- "What actually drives pricing power in a saturated market?"

XGBoost is our primary prediction model. It works by building hundreds of small decision trees in sequence, where each new tree focuses on correcting the mistakes of the ones before it. This approach is particularly good at capturing complex, non-linear relationships -- for example, the idea that a third bedroom adds more value in a suburban neighborhood than in a downtown studio market.

After the model makes its predictions, we use a technique called SHAP (SHapley Additive exPlanations) to understand why it made each prediction. SHAP values show exactly how much each feature pushed a particular prediction up or down. This is critical because a model that predicts well but cannot explain itself is not useful for making business decisions.

We chose XGBoost because published research on Airbnb pricing consistently shows it outperforms simpler models. We added SHAP because our goal is not just accurate prediction -- it is actionable explanation.

### VADER Sentiment Analysis -- "Does review quality affect listing success?"

VADER (Valence Aware Dictionary and sEntiment Reasoner) is a text analysis tool that reads guest reviews and scores them as positive, negative, or neutral. It does not understand language the way a human does -- instead, it uses a dictionary of words and phrases that have been pre-scored for emotional tone, along with rules for handling things like negation ("not good"), capitalization, and punctuation.

We run VADER on the full text of guest reviews for each listing, then calculate an average sentiment score per listing. This score becomes an additional feature that we feed into our prediction models, allowing us to test whether the emotional tone of reviews -- beyond just the star rating -- has a measurable effect on listing success.

We chose VADER because it is well-suited to short, informal text like online reviews, and it does not require a large training dataset to work.

---

## 5. Key Terminology

**R-squared (R2):** A number between 0 and 1 that measures how well a model fits the data. An R-squared of 1.0 means the model perfectly explains all variation in the data. An R-squared of 0.0 means the model explains nothing. In practice, a good predictive model typically falls in the 0.6 to 0.8 range for this type of data.

**MSE / MAE / RMSE:** Three different ways to measure how far off a model's predictions are from the actual values. MSE (Mean Squared Error) penalizes large errors more heavily. MAE (Mean Absolute Error) treats all errors equally. RMSE (Root Mean Squared Error) is the square root of MSE, which puts the error back into the same units as the original data (dollars, in our case). For all three, lower numbers mean better predictions.

**Feature:** Any measurable property of a listing that we use as input to a model. Examples include price, number of bedrooms, review score, neighborhood, and number of amenities. A dataset with 75 columns has 75 potential features.

**Target variable:** The thing we are trying to predict. In our case, the primary target is listing price. Everything else is a feature used to predict it.

**Training/test split:** Before building a model, we divide our data into two parts: a training set (80% of listings) used to build the model, and a test set (the remaining 20%) used to evaluate it. The model never sees the test data during training, so its performance on the test set tells us how well it would work on new, unseen listings.

**Clustering:** A technique for grouping similar items together without telling the algorithm what the groups should look like in advance. The algorithm discovers natural groupings based on patterns in the data.

**SHAP values:** A method for explaining individual predictions. For any single listing, SHAP values show which features pushed the predicted price higher and which pushed it lower, and by how much. This turns a "black box" model into something we can interpret and act on.

**Occupancy proxy:** An estimate of how often a listing is actually booked. Since we cannot see real booking data, we estimate occupancy from the availability calendar -- a listing that is unavailable on many dates is likely booked more often. This is an approximation, not a direct measurement.

**Feature engineering:** The process of creating new, useful measurements from existing data. For example, we might calculate "number of competing listings within 1 mile" using each listing's latitude and longitude. The raw data does not contain this number, but we can derive it. Good feature engineering often matters more than the choice of model.

---

## 6. How to Read the Results

This section explains the main visualizations and metrics you will encounter in our analysis.

### Cluster Map

This is a geographic map of Austin with each listing plotted as a colored dot. The color represents which market segment (cluster) the listing belongs to. Listings in the same cluster share similar characteristics -- price range, property type, review quality, and so on. Use this map to identify which parts of Austin are saturated with similar listings and which neighborhoods have less competition. Areas with dense concentrations of one color indicate zones where many listings are competing for the same type of guest.

### SHAP Summary Plot

This is the most important chart for understanding what drives pricing. It looks like a horizontal strip chart with one row per feature, ranked from most important (top) to least important (bottom).

- Features at the top of the chart have the strongest influence on price predictions.
- Each dot represents one listing. The dot's color indicates the value of that feature for that listing: red means the listing has a high value for that feature, blue means a low value.
- The dot's position on the horizontal axis shows the impact on the predicted price: dots to the right pushed the prediction higher, dots to the left pushed it lower.

For example, if the "number of bedrooms" row shows red dots clustered to the right, it means listings with more bedrooms tend to have higher predicted prices.

### Model Comparison Chart

This chart compares how well each model performed. There are typically two things to look at:

- **R-squared bars:** Taller bars mean the model explains more of the variation in price. Compare the bar heights across models to see which one fits the data best.
- **MAE / RMSE bars:** Shorter bars mean the model makes smaller errors. A model with high R-squared and low error metrics is performing well.

The comparison between Linear Regression and XGBoost is the key takeaway: the gap between them shows how much we gain by using a more sophisticated approach.

### Correlation Heatmap

This is a grid showing how strongly each pair of features is related to each other. Each cell is colored based on the strength and direction of the relationship:

- **Dark red or warm colors:** Strong positive correlation. When one feature increases, the other tends to increase as well (e.g., number of bedrooms and number of bathrooms).
- **Dark blue or cool colors:** Strong negative correlation. When one feature increases, the other tends to decrease.
- **Light or neutral colors:** Little to no relationship between the two features.

This chart helps identify which features move together and which ones provide independent information. Features that are highly correlated with each other may be redundant in a model.

---

## 7. Ethics Discussion

### Data Privacy

Our primary dataset comes from Inside Airbnb, which scrapes publicly visible information from Airbnb listing pages. No private guest data is included in our analysis. However, the dataset does contain host names and listing IDs, which are publicly visible on the Airbnb platform. We use this data solely for academic analysis and do not attempt to identify or contact any individuals.

### Potential for Misuse

Saturation analysis of the kind we perform could be used by large property management companies to identify underserved market segments and strategically expand into them. While this might be efficient from a business standpoint, it could accelerate the displacement of individual hosts who lack the resources to compete with institutional operators. Our analysis is intended to inform balanced decision-making, not to enable market domination by any single actor.

### Impact on Local Housing

Short-term rentals have a documented effect on local housing markets. When residential properties are converted to full-time Airbnb listings, they are removed from the long-term rental supply, which can contribute to rising rents and housing shortages for local residents. Our analysis of saturation patterns could inform policy discussions about how to balance the economic benefits of short-term rentals against the need for affordable housing in Austin.

### Algorithmic Bias

Our models are trained on historical listing data, which reflects existing pricing patterns across Austin's neighborhoods. If certain neighborhoods have historically been undervalued or overvalued due to systemic factors unrelated to listing quality, our models may learn and perpetuate those patterns. We acknowledge this limitation and note that model predictions should not be interpreted as what a listing "should" cost, but rather as what the data suggests it would cost given current market conditions.

### Recommendation

Any business decisions informed by this analysis should weigh the interests of multiple stakeholders -- not just platform profitability or host revenue, but also the well-being of local communities, the availability of affordable housing, and the equitable treatment of hosts across different neighborhoods and income levels.

---

## 8. References

1. Inside Airbnb. "Get the Data." Accessed 2026. https://insideairbnb.com/get-the-data/
2. AirDNA. "2026 U.S. Short-Term Rental Outlook Report." https://www.airdna.co/outlook-report
3. New Silver. "The Airbnb Collapse: Everything You Need to Know in 2026." https://newsilver.com/the-lender/airbnb-collapse/
4. AirDNA. "6 Airbnb Growth Trends Fueling the U.S. STR Market in 2025." https://www.airdna.co/blog/airbnb-growth-trends
5. Engine. "The 2025 Hospitality Showdown: Airbnb vs Hotels." https://engine.com/travel-trends-tech/the-2025-hospitality-showdown
6. iGMS. "Navigating the Airbnb Bust: A Comprehensive Guide." https://www.igms.com/airbnb-bust/
7. Awning. "Short-Term Rental Laws in 2025." https://awning.com/post/short-term-rental-laws-in-2025
8. U.S. Bureau of Labor Statistics. https://www.bls.gov/
9. Airbnb, Inc. "Investor Relations." https://investors.airbnb.com/
