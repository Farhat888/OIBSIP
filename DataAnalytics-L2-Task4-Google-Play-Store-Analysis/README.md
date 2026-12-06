# Google Play Store Analysis

An exploratory data analysis (EDA) project focused on understanding the Google Play Store app ecosystem through app metadata and user reviews. The project covers data cleaning, app category and rating patterns, installs, pricing, estimated revenue, and review sentiment. It also includes interactive Plotly visualizations for exploring the results.

## Project Objectives

- Understand how apps are distributed across Google Play Store categories.
- Explore app ratings and the relationship between app size and installs.
- Compare the availability of free and paid apps and examine paid-app pricing.
- Estimate potential revenue from paid apps across categories.
- Analyze user review sentiment overall and across app categories.

## Dataset

The project uses two publicly available Kaggle datasets:

| Dataset | Description | Original records |
|---|---|---:|
| Google Play Store Apps | App name, category, rating, reviews, size, installs, type, price, and other app metadata | 10,841 |
| Google Play Store User Reviews | App names, translated review text, and review sentiment fields | 64,295 |

**Source:** [Google Play Store Apps and User Reviews – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

The original CSV files are stored in `data/raw/`. Cleaned datasets are stored in `data/processed/`.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- VADER Sentiment Analysis

## Project Workflow

1. **Data loading and inspection** – loaded both datasets and examined their structure, data types, missing values, and duplicate records.
2. **Data cleaning and preparation** – handled duplicate and invalid records, standardized relevant columns, converted numeric fields, and prepared the app and review datasets for analysis.
3. **Exploratory data analysis** – investigated app categories, ratings, app size, installs, and content-related patterns.
4. **Pricing and revenue analysis** – compared free and paid apps, explored paid-app price distributions, and calculated an estimated revenue proxy using installs multiplied by listed price.
5. **Sentiment analysis** – applied VADER to review text and compared positive, neutral, and negative sentiment overall and by app category.
6. **Interactive visualizations** – created Plotly charts to explore category distribution, ratings, app size versus installs, paid-app prices, review sentiment, and app-level comparisons.

## Key Findings

- **Category distribution:** FAMILY, GAME, and TOOLS are the most represented app categories, together accounting for approximately 37.72% of the apps.
- **App ratings:** Most apps have ratings between 4.0 and 5.0, with the highest concentration around 4.4–4.6.
- **Category ratings:** EVENTS has the highest average rating (4.44), while DATING has the lowest (3.97).
- **Free vs. paid:** Approximately 92.61% of apps are free and 7.39% are paid.
- **App size and installs:** No clear relationship was observed between app size and install counts. Apps of different sizes appear across a wide range of install levels.
- **Paid-app pricing:** Most paid apps are priced between $1 and $5. The distribution is right-skewed, with a small number of high-priced apps.
- **Estimated revenue:** FAMILY leads the estimated revenue analysis at approximately $185.78 million, followed by LIFESTYLE and GAME.
- **Review sentiment:** VADER classified approximately 68.02% of analyzed reviews as positive, 19.76% as negative, and 12.22% as neutral.
- **Category sentiment:** COMICS had the highest positive sentiment share (86.7%), while VIDEO_PLAYERS had the highest negative sentiment share (31.9%).

## Important Limitations

- The dataset contains historical Google Play Store data, with app update dates extending back to 2018. The findings should not be treated as a description of today's app market.
- Install counts are supplied in predefined ranges rather than as exact download totals.
- Estimated revenue is a rough analytical proxy calculated as `Installs × Price`. It is not actual revenue and does not account for in-app purchases, advertising, platform fees, refunds, or other revenue sources.
- VADER is a rule-based sentiment tool. Its classifications reflect the emotional tone of review text and are not definitive measures of customer satisfaction.
- Sentiment percentages for categories with relatively few matched reviews should be interpreted cautiously.

## Repository Structure

```text
DataAnalytics-L2-Task4-Google-Play-Store-Analysis/
├── data/
│   ├── raw/
│   │   ├── googleplaystore.csv
│   │   └── googleplaystore_user_reviews.csv
│   └── processed/
│       ├── googleplaystore_apps_cleaned.csv
│       └── googleplaystore_reviews_cleaned.csv
├── notebooks/
│   └── google_play_store_analysis.ipynb
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly vaderSentiment jupyter
   ```

3. Open the notebook from the `notebooks/` directory:

   ```bash
   jupyter notebook google_play_store_analysis.ipynb
   ```

4. Run the notebook cells in order. The notebook reads the raw CSV files from the relative `../data/raw/` path.

## Notebook

[Open the Google Play Store Analysis notebook](notebooks/google_play_store_analysis.ipynb)
