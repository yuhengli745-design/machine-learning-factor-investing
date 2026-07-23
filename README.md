# Enhancing Factor-Based Investment Strategies Using Machine Learning

## Project Overview

This project investigates whether machine-learning techniques can improve traditional equity factor strategies.

Using historical CRSP–Compustat data obtained through WRDS, the analysis constructs five established firm characteristics and compares traditional linear models with nonlinear machine-learning methods. The models are evaluated through both stock-level return prediction and value-weighted long-short portfolio performance.

The main finding is that machine learning produces only very small improvements in individual-stock return prediction. However, Random Forest generates a stronger nonlinear cross-sectional ranking and better historical portfolio performance than the linear alternatives during the final out-of-sample period.

## Research Design

### Data and Sample

The formal analysis covers January 2000 to November 2025 and contains:

- 1,041,833 stock-month observations;
- 9,965 unique securities;
- U.S.-incorporated common equities;
- NYSE, AMEX, and NASDAQ listings;
- non-financial firms, excluding SIC codes 6000–6999;
- active and inactive securities.

Monthly market data are obtained from CRSP and annual accounting data are obtained from Compustat through the CRSP–Compustat merged database.

To reduce look-ahead bias, annual accounting information is subject to a minimum six-month publication lag before it can be used as a model input. Momentum is calculated only when all required return observations correspond to consecutive calendar months.

The sample retains inactive securities. A separate audit shows that 74.82% of securities cease appearing before the final sample month, reducing reliance on a current-survivor universe. CRSP delisting flags are retained and documented rather than being used to remove observations mechanically.

### Firm Characteristics

Five established firm characteristics are constructed:

1. **Book-to-Market** — book equity divided by market capitalisation;
2. **Size** — natural logarithm of market capitalisation;
3. **Momentum** — cumulative return from month \(t-12\) to month \(t-2\);
4. **Operating Profitability** — operating profit scaled by book equity;
5. **Investment** — annual growth in total assets.

Characteristics are converted into monthly cross-sectional percentile ranks scaled to the interval \([-1,1]\).

### Prediction Target

The prediction target is the total return in the immediately following calendar month:

\[
R_{i,t+1}
\]

A calendar-continuity check ensures that the target is not constructed across missing months.

### Chronological Sample Split

The data are divided chronologically rather than randomly:

| Sample | Period | Purpose |
|---|---|---|
| Training | 2000–2014 | Model estimation |
| Validation | 2015–2019 | Hyperparameter selection |
| Test | 2020–2025 | Final out-of-sample evaluation |

The test period is not used for model fitting or hyperparameter selection.

## Models

The following models are evaluated:

- Ordinary Least Squares;
- Elastic Net;
- Random Forest Regression;
- Gradient Boosting Regression Trees.

OLS provides a transparent linear benchmark. Elastic Net introduces regularisation and variable selection. Random Forest and Gradient Boosting allow nonlinear relationships and interactions among the five characteristics.

## Predictive Performance

Stock-level prediction is evaluated using mean squared error and out-of-sample \(R^2\), relative to a historical-mean return benchmark.

| Model | Test MSE | Out-of-Sample \(R^2\) |
|---|---:|---:|
| OLS | 0.077662 | 0.0532% |
| Random Forest | 0.077680 | 0.0303% |
| Gradient Boosting | 0.077646 | 0.0742% |
| Elastic Net | 0.077704 | 0.0000% |

Gradient Boosting achieves the lowest test MSE and the highest out-of-sample \(R^2\). However, the improvements relative to the historical-mean benchmark are economically small.

Elastic Net selects no nonzero coefficients and therefore reduces to the historical-mean forecast. This is retained as a legitimate model-selection result rather than treated as a computational error.

## Portfolio Construction

For each model and portfolio-formation month:

- stocks are ranked using their predicted next-month returns;
- the highest-ranked decile forms the long leg;
- the lowest-ranked decile forms the short leg;
- securities are weighted by market capitalisation within each leg;
- the strategy return equals the long-leg return minus the short-leg return.

Portfolio weights are formed using information available at month \(t\), while returns are realised in month \(t+1\).

## Out-of-Sample Portfolio Results

The final test period contains 71 monthly observations.

| Model | Annualised Return | Annualised Volatility | t-Statistic | Maximum Drawdown |
|---|---:|---:|---:|---:|
| OLS | -0.47% | 31.68% | 0.34 | -63.08% |
| Random Forest | 15.43% | 28.59% | 1.56 | -30.66% |
| Gradient Boosting | 10.20% | 32.79% | 1.10 | -52.52% |

Random Forest produces the strongest model-based portfolio performance. Gradient Boosting has the best stock-level prediction accuracy, demonstrating that point-prediction accuracy and portfolio-ranking value are not identical objectives.

The traditional Momentum portfolio produces an annualised return of 15.03%, compared with 15.43% for Random Forest. However, Random Forest has lower annualised volatility and a substantially smaller maximum drawdown over the same test period.

## Transaction-Cost Sensitivity

Drift-adjusted average monthly turnover is approximately 37.73%.

| Cost Assumption | Annualised Return |
|---|---:|
| Gross | 15.43% |
| 10 basis points | 14.92% |
| 25 basis points | 14.16% |
| 50 basis points | 12.89% |

These estimates are sensitivity scenarios rather than directly achievable investor returns. They do not fully incorporate security-specific bid–ask spreads, market impact, liquidity constraints, commissions, or short-selling costs.

## Factor Regression

Random Forest portfolio returns are regressed on the Fama–French five factors and Momentum using Newey–West standard errors.

The gross portfolio produces:

- monthly alpha of approximately 1.25%;
- compounded annualised alpha of 16.11%;
- Newey–West t-statistic of 2.25;
- p-value of 0.0246.

Under the 50-basis-point cost assumption, annualised alpha remains positive at 13.67%, but the p-value increases to 0.0534 and no longer meets the conventional 5% significance threshold.

Because several models are evaluated before Random Forest is selected for deeper analysis, these alpha estimates should be interpreted as exploratory rather than as a purely confirmatory test of a single prespecified strategy.

## Robustness Checks

The notebook includes:

- calendar-continuity checks for Momentum and future returns;
- accounting-information lag validation;
- inactive-security and delisting-flag audits;
- same-period comparison of traditional and machine-learning portfolios;
- transaction-cost sensitivity analysis;
- Fama–French factor regression;
- leave-one-year-out analysis;
- Random Forest random-seed robustness checks.

Random-seed tests using random states 7, 42, and 2026 produce very similar prediction errors and positive out-of-sample \(R^2\) values. Annualised portfolio returns range from 8.53% to 15.43%, indicating that the direction of the result is stable, although its magnitude remains sensitive to small ranking changes.

## Interpretation

The results provide qualified support for the use of machine learning in factor investing.

Machine learning does not accurately forecast the absolute monthly return of each security. Its primary economic contribution is instead the nonlinear combination and cross-sectional ranking of established characteristics.

The central conclusion is:

> Machine learning can enhance factor-based investing primarily by improving the nonlinear combination and cross-sectional ranking of established characteristics, rather than by accurately forecasting the absolute return of each security.

The result is nevertheless regime-dependent. Returns are negative in four of the six test-period calendar years, while a substantial proportion of full-period performance is concentrated in 2021 and 2022. When 2022 is excluded, the estimated alpha becomes statistically insignificant.

## Limitations

Important limitations include:

- only five firm characteristics are used;
- the analysis covers one national equity market;
- the final test period contains only 71 months;
- the model is not re-estimated through a rolling or expanding window;
- no additional minimum-price or liquidity screen is imposed;
- transaction costs do not fully represent market impact or short-selling frictions;
- a small number of CRSP delisting observations have excluded delisting returns;
- historical backtest performance does not imply future profitability.

## Technology Stack

- Python;
- pandas and NumPy;
- scikit-learn;
- statsmodels;
- Matplotlib;
- Jupyter Notebook.

## Repository Contents

```text
machine-learning-factor-investing/
├── README.md
├── .gitignore
└── machine_learning_factor_investing.ipynb
```

The committed Notebook contains the complete research workflow, explanatory Markdown, model results, robustness checks, tables, and figures.

## Data Availability

The analysis uses proprietary CRSP and Compustat data accessed through WRDS.

The underlying dataset cannot be redistributed because it is subject to institutional licensing restrictions. Consequently, the raw data are not included in this repository. Researchers with valid WRDS access can reconstruct the sample using the selection rules and variable definitions documented in the Notebook.

The saved Notebook outputs can be reviewed directly on GitHub without rerunning the analysis.

## Selected References

- Fama, E. F., and French, K. R. (1992). [The Cross-Section of Expected Stock Returns](https://onlinelibrary.wiley.com/doi/10.1111/j.1540-6261.1992.tb04398.x). *The Journal of Finance*, 47(2), 427–465.
- Jegadeesh, N., and Titman, S. (1993). [Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency](https://onlinelibrary.wiley.com/doi/10.1111/j.1540-6261.1993.tb04702.x). *The Journal of Finance*, 48(1), 65–91.
- Fama, E. F., and French, K. R. (2015). [A Five-Factor Asset Pricing Model](https://www.sciencedirect.com/science/article/pii/S0304405X14002323). *Journal of Financial Economics*, 116(1), 1–22.
- Zou, H., and Hastie, T. (2005). [Regularization and Variable Selection via the Elastic Net](https://rss.onlinelibrary.wiley.com/doi/10.1111/j.1467-9868.2005.00503.x). *Journal of the Royal Statistical Society: Series B*, 67(2), 301–320.
- Gu, S., Kelly, B., and Xiu, D. (2020). [Empirical Asset Pricing via Machine Learning](https://academic.oup.com/rfs/article/33/5/2223/5758276). *The Review of Financial Studies*, 33(5), 2223–2273.

## Disclaimer

This repository is an academic research project. It does not constitute investment advice, and the historical results should not be interpreted as evidence of future investment performance.
