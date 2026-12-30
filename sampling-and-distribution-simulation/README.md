# Sampling and Distribution Simulation

- [Completed lab notebook](sampling_and_distribution_simulation.ipynb)
- [Assignment brief](sampling-and-distribution-simulation-brief.pdf)

## Overview

The aim of this project was to explore the relationship between theoretical probability distributions and distributions obtained by sampling.

The brief asks how sums and averages of independent draws change a distribution and how closely simulated samples follow the theoretical result.

## Implementation

- Used quantile plots to compare samples from uniform and Beta distributions with a Beta(10, 12) reference distribution.
- Calculated and visualised the distribution obtained from the independent sum of two chi-squared random variables.
- Generated samples from the distribution of a sample mean and compared the resulting histograms with the theoretical probability densities.

## Observations

From the sample mean plots, as the sample size increases the spread of the sample means decreases and the density becomes more concentrated. The simulated histograms follow the theoretical probability density plots.

## Running the notebook

Open [sampling_and_distribution_simulation.ipynb](sampling_and_distribution_simulation.ipynb) after installing the repository dependencies.

## Folder structure

~~~text
sampling-and-distribution-simulation/
├── README.md
├── sampling-and-distribution-simulation-brief.pdf
└── sampling_and_distribution_simulation.ipynb
~~~
