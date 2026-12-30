# Applied Statistics

This repository contains four statistical computing projects completed during my MSc in Artificial Intelligence. The projects make use of Python to implement statistical methods, simulate distributions and compare the results obtained from the experiments with theoretical results.

## Projects

The PDFs set the theory and practical questions. Open the completed notebook in each project for my calculations, plots and observations.

Click a project name for its overview, implementation details, and instructions for running the notebook.

| Project | Description | Documents |
| --- | --- | --- |
| [Probability Measures and Exponential Distributions](probability-measures-and-exponential-distributions/README.md) | Implementation and testing of counting, length and exponential probability measures. | [Completed notebook](probability-measures-and-exponential-distributions/probability_measures_and_exponential_distributions.ipynb)<br><br>[Assignment brief](probability-measures-and-exponential-distributions/probability-measures-and-exponential-distributions-brief.pdf) |
| [Sampling and Distribution Simulation](sampling-and-distribution-simulation/README.md) | Comparison of probability distributions, sums of random variables and sample means. | [Completed notebook](sampling-and-distribution-simulation/sampling_and_distribution_simulation.ipynb)<br><br>[Assignment brief](sampling-and-distribution-simulation/sampling-and-distribution-simulation-brief.pdf) |
| [Limit Theorems and Maximum Likelihood Estimation](limit-theorems-and-maximum-likelihood-estimation/README.md) | Simulation of convergence, normal approximations and maximum likelihood estimation. | [Completed notebook](limit-theorems-and-maximum-likelihood-estimation/limit_theorems_and_maximum_likelihood_estimation.ipynb)<br><br>[Assignment brief](limit-theorems-and-maximum-likelihood-estimation/limit-theorems-and-maximum-likelihood-estimation-brief.pdf) |
| [GDP Regression and Hypothesis Testing](gdp-regression-and-hypothesis-testing/README.md) | Modelling GDP growth and evaluating regression estimators and hypothesis tests. | [Completed notebook](gdp-regression-and-hypothesis-testing/gdp_regression_and_hypothesis_testing.ipynb)<br><br>[Assignment brief](gdp-regression-and-hypothesis-testing/gdp-regression-and-hypothesis-testing-brief.pdf) |

## Setup

Install the Python dependencies in a virtual environment from the repository root:

```bash
pip install -r requirements.txt
```

The GDP and daily-returns notebooks need internet access to fetch their data. The other two notebooks run locally. The requirements keep pandas below version 3 for the World Bank reader.

## Folder structure

~~~text
Applied-Statistics/
├── README.md
├── .gitignore
├── gdp-regression-and-hypothesis-testing/
│   ├── README.md
│   ├── gdp-regression-and-hypothesis-testing-brief.pdf
│   └── gdp_regression_and_hypothesis_testing.ipynb
├── limit-theorems-and-maximum-likelihood-estimation/
│   ├── README.md
│   ├── limit-theorems-and-maximum-likelihood-estimation-brief.pdf
│   └── limit_theorems_and_maximum_likelihood_estimation.ipynb
├── probability-measures-and-exponential-distributions/
│   ├── README.md
│   ├── probability-measures-and-exponential-distributions-brief.pdf
│   └── probability_measures_and_exponential_distributions.ipynb
├── requirements.txt
└── sampling-and-distribution-simulation/
    ├── README.md
    ├── sampling-and-distribution-simulation-brief.pdf
    └── sampling_and_distribution_simulation.ipynb
~~~
