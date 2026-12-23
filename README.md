# Liver Disease Analysis

This project analyzes a Mayo Clinic clinical trial in patients with primary
biliary cholangitis (PBC), a chronic liver disease. The goal is to evaluate
whether D-penicillamine reduces mortality compared with placebo.

**[View the full report](https://magal88.github.io/Liver-Disease-Analysis/)**

## Study Cohort

The analysis included 312 patients: 154 received placebo and 158 received
D-penicillamine.

![Patient characteristics](figures/demographic-1.png)

## Laboratory values by treatment group

![Laboratory values](figures/lab_boxplots-1.png)

## Survival

No significant difference in survival was found between the two groups
(HR = 1.06, 95% CI: 0.75-1.50).

![Kaplan-Meier curves](figures/km_curves-1.png)

## Outcome by disease stage

![Outcome by disease stage](figures/stage_outcome-1.png)

## Methods

Kaplan-Meier curves, log-rank test, Cox models and competing risks analysis.

## Requirements

R version 4.4.1

| Package | Version | Use |
|---|---|---|
| tidyverse | 2.0.0 | Data manipulation and plots |
| survival | 3.8.6 | Kaplan-Meier, log-rank test and Cox models |
| ggsurvfit | 1.2.1 | Survival curves |
| tidycmprsk | 1.1.2 | Competing risks analysis |
| tableone | 0.13.2 | Baseline characteristics table |
| broom | 1.0.13 | Model results as tables |
| knitr | 1.51 | Report tables |
| kableExtra | 1.4.0 | Table styling |
| gridExtra | 2.3 | Multiple plots in one figure |
| networkD3 | 0.4.1 | Sankey diagram |

Install the packages with:

```r
install.packages(c("tidyverse", "survival", "ggsurvfit", "tidycmprsk", "tableone", "broom", "knitr", "kableExtra", "gridExtra", "networkD3"))
```

## Data

[UCI Machine Learning Repository](https://doi.org/10.24432/C5R02G) (CC BY 4.0)

## Author

Magali Eisik | [LinkedIn](https://www.linkedin.com/in/magali-eisik/)
