# AML & Fraud Exploratory Analysis in R

**Where should an anti-money-laundering analyst look first?**

An exploratory analysis of a transaction dataset (location, merchant, transaction amount, customer age and a fraud label), written in R with the tidyverse. The goal was to narrow a broad monitoring problem down to a focused place to start investigating.

## What I looked at

1. **Fraud rate by location**: cross-tabulated with `dplyr` and charted with `ggplot2`. San Francisco showed the highest share of fraudulent transactions and New York the lowest.
2. **Fraud rate by merchant**: grouped bar charts with a colour-blind-friendly `viridis` palette. Both merchants had more legitimate than fraudulent transactions, but ABC Corp carried more reported fraud than XYZ Inc.
3. **Transaction amount vs. age**: box plots for outliers and skew. Transaction amount separated fraud far better than age, with transactions of **$1,500 and above** most worth a second look.

## Recommendation

Start monitoring where the signals overlap: **San Francisco, ABC Corp, transactions between $1,500 and $4,000**.

## Run it

Open `fraud_eda.qmd` in RStudio (Quarto) with `tidyverse`, `tidymodels`, `viridis` and `colorspace` installed, and point the `read.csv()` path to your copy of `fraud_dataset.csv`.

---

[Tasnim Shairy](https://github.com/tshairy) · R · tidyverse · ggplot2 · Quarto
