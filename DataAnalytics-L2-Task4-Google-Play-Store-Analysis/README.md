# Google Play Store Analysis

An exploratory data analysis (EDA) project examining the Google Play Store app ecosystem using app metadata and user reviews. The project covers data quality, category distribution, ratings, installs, pricing, estimated revenue, and review sentiment, with Plotly charts for interactive exploration.

## Project Objectives

- Understand how applications are distributed across Google Play Store categories.
- Explore app ratings and compare rating patterns across categories and app types.
- Examine app sizes and install-count patterns.
- Compare free and paid applications and investigate paid-app pricing.
- Estimate a revenue proxy for paid applications across categories.
- Analyze review sentiment overall and across app categories.

## Dataset

The project uses two public Kaggle datasets:

| Dataset | Contents | Original records |
|---|---|---:|
| [Google Play Store Apps](https://www.kaggle.com/datasets/lava18/google-play-store-apps) | App name, category, rating, reviews, size, installs, type, price, and other metadata | 10,841 |
| Google Play Store User Reviews | App names, translated review text, and sentiment-related fields | 64,295 |

The original CSV files are stored in `data/raw/`. The cleaned outputs are saved in `data/processed/` when the notebook's cleaning section is run.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly Express
- VADER Sentiment Analysis

## Analysis Workflow

1. **Data loading and inspection** — loaded both datasets and examined their structure, data types, missing values, duplicates, and summary statistics.
2. **Data cleaning** — handled duplicate and malformed app records, missing values, inconsistent entries, and numeric conversions; prepared cleaned app and review datasets.
3. **Category analysis** — compared app counts and category shares.
4. **Ratings analysis** — examined the overall rating distribution, average ratings by category, and free-versus-paid rating patterns.
5. **Size and installs analysis** — explored app-size and install distributions and inspected their relationship.
6. **Pricing and estimated revenue** — compared free and paid apps, examined paid-app prices, and calculated an estimated revenue proxy using install counts multiplied by listed prices.
7. **Review sentiment analysis** — classified review text with VADER and compared sentiment overall and by app category.
8. **Interactive exploration** — added Plotly charts for category counts, ratings, app size versus installs, paid-app prices, review sentiment, category sentiment, and app-level comparisons.

## Key Findings

- **Category distribution:** FAMILY is the largest category with 1,943 apps, followed by GAME (1,121) and TOOLS (843). Together, they represent approximately 37.72% of the cleaned app dataset.
- **App ratings:** Most available ratings fall between 4.0 and 5.0, with the highest concentration around 4.4–4.6.
- **Category ratings:** EVENTS has the highest average rating (4.44), while DATING has the lowest (3.97).
- **Free versus paid:** Approximately 92.61% of apps are free and 7.39% are paid.
- **App size and installs:** No clear relationship was observed between app size and install counts. Apps of different sizes appear across a wide range of install levels.
- **Paid-app pricing:** Most paid apps are priced between $1 and $5. The distribution is right-skewed, with a small number of high-priced applications.
- **Estimated revenue:** FAMILY leads the estimated revenue analysis at approximately $185.78 million, followed by LIFESTYLE (approximately $57.58 million) and GAME (approximately $40.99 million).
- **Overall review sentiment:** VADER classified approximately 68.02% of analyzed reviews as positive, 19.76% as negative, and 12.22% as neutral.
- **Category sentiment:** COMICS had the highest positive sentiment share (86.7%), while VIDEO_PLAYERS had the highest negative sentiment share (31.9%). COMICS' percentage is based on a relatively small matched review sample.

## Important Methodological Notes & Limitations

- **Historical data:** The dataset contains historical Google Play Store information, with app update dates extending back to 2018. Findings should not be interpreted as a description of today's app market.
- **Install estimates:** Install counts are supplied in predefined ranges rather than exact download totals.
- **Estimated revenue:** The calculation `Installs × Price` is only a rough analytical proxy. It is not actual revenue and does not account for in-app purchases, advertising, platform fees, refunds, or other revenue sources.
- **Sentiment classification:** VADER is a rule-based tool. Its labels represent the emotional tone of review text and are not definitive measures of customer satisfaction.
- **Category mapping:** Some app names occur under multiple categories. To avoid assigning an ambiguous category, the category-level sentiment analysis uses only apps with a unique app-to-category mapping. As a result, 26,861 of 29,692 cleaned reviews were matched; 2,831 reviews were not included in the category-level comparison.
- **Small category samples:** Sentiment percentages for categories with relatively few matched reviews should be interpreted cautiously.
- **Ratings:** The rating-distribution chart excludes records with missing ratings.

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
├── requirements.txt
└── README.md
```

## How to Run

1. Clone the repository and open the project folder:

   ```bash
   git clone https://github.com/Farhat888/OIBSIP.git
   cd OIBSIP/DataAnalytics-L2-Task4-Google-Play-Store-Analysis
   ```

2. (Recommended) Create and activate a virtual environment.

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\\Scripts\\activate
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter from the project root:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/google_play_store_analysis.ipynb` and run the cells in order. The notebook reads the raw CSV files from `../data/raw/` relative to the notebook directory and writes cleaned outputs to `../data/processed/`.

## Project Notebook

[Open the Google Play Store Analysis notebook](notebooks/google_play_store_analysis.ipynb)
