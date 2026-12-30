# GDP Regression and Hypothesis Testing

- [Completed lab notebook](gdp_regression_and_hypothesis_testing.ipynb)
- [Assignment brief](gdp-regression-and-hypothesis-testing-brief.pdf)

## Overview

The aim of this project was to model the long-term growth of world GDP and investigate statistical properties of linear regression estimators.

The brief pairs a GDP growth case study with simulations of regression estimates and hypothesis tests.

## Implementation

- Retrieved annual world GDP data from the World Bank for 1960 to 2023 using country code `WLD`. The first plot’s legend reads `US GDP`.
- Applied a logarithmic transformation to the exponential growth model in order to fit a linear regression.
- Used the estimated slope to calculate the implied annual growth rate and compared predicted GDP against observed data.
- Simulated regression estimators and test statistics, compared empirical and theoretical distributions, and performed two-sided hypothesis tests.
- Investigated the effects of changing the distribution of regression errors.

## Observations

The growth model follows the long-term trend but overestimates GDP in parts of the period from approximately 2015 onwards. The regression simulations also demonstrate that changing the error distribution can affect the behaviour of the estimators.

## Running the notebook

Open [gdp_regression_and_hypothesis_testing.ipynb](gdp_regression_and_hypothesis_testing.ipynb). The first section requires an internet connection to retrieve world GDP data through pandas-datareader.

## Folder structure

~~~text
gdp-regression-and-hypothesis-testing/
├── README.md
├── gdp-regression-and-hypothesis-testing-brief.pdf
└── gdp_regression_and_hypothesis_testing.ipynb
~~~
