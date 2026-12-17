# Shelf Life of Internet Trends

A data science project analyzing how internet trends emerge, reach peak popularity, and decline over time using historical Wikipedia pageview data.  


[link](https://archittguptao7.github.io/Trend-Analyzer/standalone.html) 

## Overview

Internet trends do not remain popular for the same amount of time. This project measures and compares the lifecycle of selected trends across movies, television, games, memes, music, apps, artificial intelligence, news, and other categories.

The analysis uses the Wikimedia Pageviews API to collect daily English Wikipedia article traffic from January 2020 onward. It then extracts lifecycle metrics, normalizes and clusters trend curves, and applies survival analysis.

## Features

- Collects daily Wikipedia pageviews for selected trend-related articles
- Caches API responses locally to avoid repeated requests
- Handles missing dates and smooths daily values
- Calculates lifecycle metrics, including:
  - Time to peak
  - Half-life
  - Lifespan
  - Total attention
  - Decay-to-rise ratio
- Compares half-life across trend categories
- Generates peak-aligned lifecycle visualizations
- Groups trends with K-Means clustering
- Uses Kaplan-Meier survival analysis by category
- Exports calculated metrics to CSV

## Dataset

The primary source is the **Wikimedia REST Pageviews API**. The project uses the `en.wikipedia.org` English Wikipedia articles in the `all-access/user` pageview dataset.

The study period begins on January 1, 2020 and extends to approximately three days before the current date. The selected articles are defined in the `SEED` dictionary in the notebook.

## Methodology

1. Collect daily pageview data for each selected Wikipedia article.
2. Reindex the data to include every calendar day and fill missing values with zero.
3. Apply a 7-day rolling mean to reduce noise.
4. Measure excess attention relative to a pre-trend baseline.
5. Identify the peak within 365 days of the approximate trend onset.
6. Calculate:
   - **Time to peak:** From the estimated trend start to peak popularity
   - **Half-life:** Time for attention to fall to 50% of peak excess attention
   - **Lifespan:** Time from trend start until attention falls to 10% of peak or the observation period ends
   - **Total attention:** Area under the excess pageview curve
7. Align trend curves around their peaks and normalize them by peak attention.
8. Apply K-Means clustering to compare lifecycle shapes.
9. Apply Kaplan-Meier survival analysis and optional Cox proportional hazards analysis.

## Requirements

- Python 3
- pandas
- numpy
- requests
- matplotlib
- scikit-learn
- lifelines (optional for survival analysis)

Install the core dependencies with:

```bash
pip install pandas numpy requests matplotlib scikit-learn
```

To enable Kaplan-Meier survival analysis:

```bash
pip install lifelines
```

## Usage

Open the project notebook in Google Colab or a local Jupyter environment and run the cells in order.

The main workflow is:

```python
main()
```

This performs data collection, metric extraction, clustering, visualization, and survival analysis.

## Adding or Updating Trends

Edit the `SEED` dictionary in the notebook. Each entry follows this format:

```python
"Wikipedia_article_title": ("category", "approximate-onset-date")
```

Example:

```python
"ChatGPT": ("ai", "2022-11-30")
```

Use exact English Wikipedia article titles, with underscores between words. Verify titles on Wikipedia before relying on the results.

## Generated Output

The project creates a `trend_output/` directory containing:

- `trend_metrics.csv` - Calculated lifecycle metrics for each usable trend
- `lifecycles.png` - Peak-aligned trend curves
- `halflife_by_category.png` - Half-life comparison by category
- `shape_clusters.png` - K-Means lifecycle clusters
- `survival_by_category.png` - Kaplan-Meier survival curves
- `cache_2020_2026/` - Cached daily pageview data

## Key Findings

The analysis shows that internet trends follow several distinct lifecycle patterns:

- Short-lived news events often reach their peak quickly and lose attention within days or weeks.
- Games, television series, and entertainment releases may remain relevant for longer periods.
- Some cultural terms and online trends can maintain attention for months or years.
- K-Means clustering identifies groups of trends with similar rise-and-fall shapes.
- Wikipedia pageviews are a useful proxy for public attention, but they do not capture every form of online activity.

## Limitations

- Wikipedia article views do not represent all social media, search, streaming, or news activity.
- The study is limited to selected English-language Wikipedia articles.
- Approximate onset dates are used to locate lifecycle periods.
- Pageview counts measure attention to an article rather than public sentiment or engagement.
- Trends still active at the end of the observation period may have incomplete or right-censored lifespans.

## Future Improvements

- Add Google Trends, YouTube, and social media datasets
- Expand the analysis to multiple languages and regions
- Build models to predict the lifespan of emerging trends
- Detect recurring or revived popularity patterns
- Apply advanced forecasting and survival regression techniques

## License

Add a license to the repository if you intend to define reuse, modification, and distribution terms.
