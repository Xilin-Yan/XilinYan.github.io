---
title: "Stock selection and portfolio weighting"
collection: portfolio
order: 4
excerpt: "A comparison of stock selection models and the effect of changing portfolio weights while holding the selected stocks fixed."
---

I combined company fundamentals with stock prices to build a dataset of 4,305 companies. I compared classification and regression models using five-fold cross-validation and selected a boosted regression model for a simulated portfolio of 12 stocks.

To isolate the effect of position size, I kept the 12 stocks selected by each model fixed within each fold and changed only their weights. More concentrated weights reduced losses for one regression model and increased them for another. The comparison covers a single historical period.

[Analysis, aggregate results, and code](https://github.com/Xilin-Yan/stock-portfolio-selection)
