# How accurate are the NBP's inflation forecasts?

The National Bank of Poland (NBP) publishes inflation forecasts three times a year. The goal of my project was to determine how accurate they are and how they compare with models I created in Python. I matched 157 NBP forecasts from 2008–2025 with the actual inflation reported by GUS (Statistics Poland). Using pandas and NumPy, I built three models: a naive guess, a linear model and a multivariable model incorporating wage growth, oil prices and the euro/złoty exchange rate. To avoid look-ahead bias, each model used only data available before each forecast.

I assessed the models using mean absolute error and a binomial hypothesis test. Across 49 one-year-ahead forecasts, the NBP missed actual inflation by 1.92 percentage points on average, compared with 2.93–3.61 for my models, and performed significantly better than each of them (p < 0.05). An interesting observation appeared in 2022: the NBP's March 2021 report predicted 2.8% inflation, while the actual figure was 14.4%. The multivariable model was not significantly better than the linear one despite its higher complexity (p = 0.25), a likely sign of overfitting.

Mean absolute error of one-year-ahead forecasts (percentage points):

| NBP | Multivariable | Linear | Naive |
|-----|---------------|--------|-------|
| 1.92 | 2.93 | 3.07 | 3.61 |
