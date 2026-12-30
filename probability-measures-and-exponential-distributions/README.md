# Probability Measures and Exponential Distributions

- [Completed lab notebook](probability_measures_and_exponential_distributions.ipynb)
- [Assignment brief](probability-measures-and-exponential-distributions-brief.pdf)

## Overview

The aim of this project was to implement different types of measures in Python and test whether they satisfy their mathematical properties.

The brief moves from a density and its cumulative distribution to computational checks of probability measures.

## Implementation

- Implemented the counting measure using Python sets and tested its additivity.
- Created an interval class and implemented a length measure for intervals.
- Used SciPy to evaluate an exponential distribution and plot its probability density function.
- Calculated interval probabilities by integrating the density and compared them with the differences between cumulative distribution function (CDF) values.

The two methods of calculating probabilities can be compared in the notebook. The density plot also demonstrates how the exponential distribution decreases as the value of x increases.

## Running the notebook

Install the dependencies from the repository root and open [probability_measures_and_exponential_distributions.ipynb](probability_measures_and_exponential_distributions.ipynb) in Jupyter. Run the cells in order to view the calculations and plots.

## Folder structure

~~~text
probability-measures-and-exponential-distributions/
├── README.md
├── probability-measures-and-exponential-distributions-brief.pdf
└── probability_measures_and_exponential_distributions.ipynb
~~~
