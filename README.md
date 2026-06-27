# TikTok Customer Analysis Review

This repository contains a small Python workflow for collecting, cleaning, and summarizing Google Play review content related to TikTok.

## Contents
- `scrape_reviews.py` — fetches app page content and extracts review-like records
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
View the generated summary report here: [review.html](review.html)

## Notes
The current workflow uses publicly accessible Google Play page content as a practical input source and generates a structured dataset plus a summary report for later analysis.
