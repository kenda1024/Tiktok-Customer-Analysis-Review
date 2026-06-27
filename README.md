# TikTok Customer Analysis Review

This repository collects the complete rolling one-calendar-month window of US-English TikTok reviews exposed by Google Play, cleans the records, and builds a self-contained analysis report.

## Contents
- `scrape_reviews.py` — paginates the newest-first Google Play review feed through the date cutoff
- `reviews_raw.json` — raw extracted review data
- `reviews_clean.csv` — cleaned tabular review data
- `review.html` — HTML summary report with key insights

## Run locally
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 scrape_reviews.py
```

## Report
View the hosted report: **[TikTok Customer Review Analysis](https://kenda1024.github.io/Tiktok-Customer-Analysis-Review/review.html)**

Repository copy: [review.html](review.html)

## Notes
- The date window is one calendar month before the run time through the run time (UTC).
- Results are for the Google Play `en`/`us` locale, not all TikTok reviews worldwide.
- Google Play does not publish a completeness guarantee for the review feed; the script paginates until it crosses the cutoff and deduplicates by review ID.
- To regenerate the CSV and HTML without fetching again, run `python3 scrape_reviews.py --from-raw`.
