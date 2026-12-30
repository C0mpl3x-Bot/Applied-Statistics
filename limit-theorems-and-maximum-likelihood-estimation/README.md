# Limit Theorems and Maximum Likelihood Estimation

- [Completed lab notebook](limit_theorems_and_maximum_likelihood_estimation.ipynb)
- [Assignment brief](limit-theorems-and-maximum-likelihood-estimation-brief.pdf)

## Overview

In this project I used simulations to demonstrate how the Law of Large Numbers and Central Limit Theorem apply to different distributions. I also made use of maximum likelihood estimation to fit a distribution to observed data.

The brief connects the sampling distribution of a mean to the law of large numbers and the central limit theorem, then applies likelihood-based fitting to observed returns.

## Implementation

- Simulated sample means and assessed their concentration around the theoretical mean.
- Compared histograms and Q-Q plots with normal approximations for different sample sizes.
- Explored cases where the conditions of the limit theorems are not satisfied, including heavy-tailed distributions.
- Calculated daily percentage changes in the Dow Jones Industrial Average and fitted a Laplace distribution by maximum likelihood. I compared my estimates with SciPy’s `laplace.fit`.

The results show why the choice of distribution and its properties need to be considered before applying a normal approximation.

## Running the notebook

Open [limit_theorems_and_maximum_likelihood_estimation.ipynb](limit_theorems_and_maximum_likelihood_estimation.ipynb) in Jupyter. The daily-returns section requests the Dow Jones Industrial Average from Stooq from 1 January 1995 to 14 November 2023 and needs internet access. The simulations run locally.

## Folder structure

~~~text
limit-theorems-and-maximum-likelihood-estimation/
├── README.md
├── limit-theorems-and-maximum-likelihood-estimation-brief.pdf
└── limit_theorems_and_maximum_likelihood_estimation.ipynb
~~~
