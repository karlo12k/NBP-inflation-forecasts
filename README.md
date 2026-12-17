# How accurate are the NBP's inflation forecasts?
The National Bank of Poland (NBP) publishes inflation predictions three times a year. The goal of my exploration was to determine how accurate the predictions of the National Bank of Poland are and how they compare with models of my own created in Python. I used 157 forecasts from NBP reports from 2008 - 2025 and matched each with the actual inflation reported by GUS (Statistics office). I mainly used pandas and NumPy libraries with which I launched three models: naive guess, linear model and a multivariable model incorporating wage growth, oil prices and the euro/zloty exchange rate. To avoid look ahead bias I specifically adjusted the code to look at the inflation data from past years at each new prediction. I assessed the models using mean absolute error and used a binomial hypothesis test for a population proportion to assess whether the advantage of one model over another could be down to chance. 

From 49 one-year ahead predictions, the NBP’s forecasts missed the actual inflation on average by 1.92 percentage points. In contrast to my models 2.93 to 3.61 percentage points the NBP performed significantly better which is supported by a statistical p-value of less than 0.05 in all cases. An interesting observation appeared during 2022 when the NBP’s march 2021 report predicted an inflation of 2.8% while the actual one was 14.4%. One of the possible reasons for that could be external factors like war in Ukraine and the post-covid era. Another interesting insight was that the multivariable model did not perform significantly better than the linear one despite its higher complexity. This is shown by a p-value of 0.25 which could result from the complex model’s additional variables adding more noise to the predictions which is an example of overfitting.


Mean absolute error of one-year-ahead forecasts (percentage points):

| NBP | Multivariable | Linear | Naive |
|-----|---------------|--------|-------|
| 1.92 | 2.93 | 3.07 | 3.61 |
