---
title: "Stock selection and portfolio weighting"
collection: portfolio
order: 6
github: "https://github.com/Xilin-Yan/stock-portfolio-selection"
analysis: "https://github.com/Xilin-Yan/stock-portfolio-selection/blob/main/analysis.md"
excerpt: "I held each model’s 12 stock picks fixed and changed only their weights to see how position size affected returns."
---

[Code on GitHub]({{ page.github }}) · [Full analysis]({{ page.analysis }}) · [Validation data]({{ page.github }}/blob/main/validation.csv)

## What changes when the stocks stay the same?

I combined company fundamentals with stock prices for 4,305 companies and compared classification and regression models in R. I chose a boosted regression model for a simulated portfolio.

Within each validation fold, I kept the top 12 stocks for each model and varied how much of the portfolio went to each one.

Across five validation folds, all six combinations of linear regression model and weighting rule lost money over the same 12 months. For one linear regression, switching from equal weights to weights that halve at each rank reduced the mean loss from **7.42% to 1.94%**. For another, the mean loss grew from **11.14% to 13.43%**. Under the new weights, the top three stocks accounted for **87.52%** of the portfolio.

[![Mean returns for two regressions and top-three portfolio concentration under equal, linear, and geometric weights.]({{ '/assets/weighting.svg' | relative_url }})]({{ '/assets/weighting.svg' | relative_url }})

I fitted the preprocessing steps before splitting the data. A stronger test would fit those steps within each training fold and evaluate on a later year.

The [Python script]({{ page.github }}/blob/main/summarize.py) reproduces the chart from aggregate results without requiring the underlying financial data.
