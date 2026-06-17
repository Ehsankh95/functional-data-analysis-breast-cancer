# functional-data-analysis-breast-cancer
Functional Data Analysis of breast cancer incidence rates using FPCA, functional regression, and statistical inference in R.
Functional Data Analysis of Breast Cancer Incidence Rates

Overview

This project applies Functional Data Analysis (FDA) techniques to investigate age-specific female breast cancer incidence rates in Australia between 1921 and 2001.

Rather than treating each year’s observations as independent values, each year is represented as a continuous function of age, allowing the underlying structure and temporal evolution of cancer incidence rates to be analysed using modern FDA techniques.

The project was completed as part of the Functional Data Analysis module at the University of Leicester.

⸻

Dataset

The dataset contains annual incidence rates of invasive female breast cancer in Australia from 1921–2001 across nine age groups.

Key characteristics:

* 81 years of observations
* 9 age groups
* Age-specific incidence rates
* Functional representation of temporal health data

Instead of analysing 729 independent observations, the data are represented as 81 functional curves, each describing incidence rates across age.

⸻

Objectives

The project aims to:

* Transform discrete observations into smooth functional curves
* Investigate age-related trends in breast cancer incidence
* Identify dominant modes of variation using Functional Principal Component Analysis (FPCA)
* Model long-term temporal changes using Functional Linear Regression
* Evaluate statistical significance using permutation-based inference

⸻

Methods

Functional Data Smoothing

* B-spline basis functions
* Cubic spline representation
* Roughness penalty smoothing
* Generalized Cross Validation (GCV) for optimal lambda selection

Exploratory Functional Analysis

* Mean function estimation
* Functional standard deviation analysis
* Variance-covariance surface analysis

Functional Principal Component Analysis (FPCA)

* Eigenvalue decomposition
* Scree plot analysis
* Varimax rotation
* Principal component score interpretation

Functional Regression

* Functional linear regression
* Era-based comparison of incidence curves
* Time-period effect estimation

Statistical Inference

* Permutation F-tests
* Functional hypothesis testing
* Significance assessment across age groups

⸻

Key Findings

Age Effect

Breast cancer incidence rates increase steadily with age across all years.

Variability Concentrated in Older Ages

The variance-covariance analysis revealed that the largest variability occurs among older age groups, indicating that long-term changes are driven primarily by older populations.

Functional Principal Components

The first two principal components explained approximately 85% of total variance:

* PC1: Overall incidence level changes
* PC2: Age-group-specific variation patterns

Temporal Trends

Analysis of FPCA scores showed a consistent upward trend in incidence rates over time.

Significant Era Differences

Functional regression and permutation testing demonstrated statistically significant differences between historical periods, confirming that breast cancer incidence patterns changed substantially throughout the twentieth century.

⸻

Technologies Used

Programming Language

* R

Libraries

* fda
* fds
* rainbow
* MASS
* pcaPP
* RCurl
* deSolve

Techniques

* Functional Data Analysis (FDA)
* B-Spline Smoothing
* Generalized Cross Validation (GCV)
* Functional Principal Component Analysis (FPCA)
* Varimax Rotation
* Functional Linear Regression
* Permutation Testing

⸻

Skills Demonstrated

* Statistical Modelling
* Functional Data Analysis
* Time-Series Interpretation
* Data Visualisation
* Scientific Computing in R
* Dimensionality Reduction
* Regression Analysis
* Hypothesis Testing

⸻

Future Improvements

Potential extensions include:

* Functional clustering of incidence curves
* Continuous-time functional regression
* Age-specific forecasting models
* Comparison with international cancer datasets
* FDA-based predictive modelling

⸻

Author

Ehsan Khajeh Amiri

MSc Artificial Intelligence for Business Intelligence
University of Leicester
