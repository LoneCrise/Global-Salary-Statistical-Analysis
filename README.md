# Global Salary Statistical Analysis Using Python

## Project Overview

This project analyses 607 global salary records to understand how salaries differ across experience levels, job roles, and work arrangements.

The analysis uses Python to perform data preparation, descriptive statistics, conditional probability, hypothesis testing, chi-square tests, and sensitivity analysis.

The main objective is to identify salary patterns, evaluate statistical evidence, and provide practical recommendations for compensation-related decisions.

## Technologies Used

- **Python** — Data analysis and statistical calculations
- **Pandas** — Data cleaning and manipulation
- **NumPy** — Numerical calculations
- **SciPy** — Statistical hypothesis testing
- **Matplotlib** — Data visualization
- **Jupyter Notebook** — Organizing and executing the analysis
- **Visual Studio Code** — Development environment

## Dataset Information

The cleaned dataset is named `ds_salaries.csv`.

| Description | Value |
|---|---:|
| Total Records | 607 |
| Original Columns | 13 |
| Prepared Columns | 19 |
| Unique Job Titles | 50 |
| Job Families | 5 |
| Experience Levels | 4 |
| Salary Bands | 4 |

The analysis-ready dataset is saved as `data/processed/ds_salaries_prepared.csv`.

### Data Preparation

The following steps were performed:

1. Checked missing values and repeated records.
2. Verified dataset identifiers.
3. Grouped 50 job titles into five Job Families.
4. Created four salary categories.
5. Defined High Salary as earning at least $120,000.
6. Classified employees into Remote, Hybrid, and On-site groups.
7. Identified potential salary outliers using experience-specific IQR boundaries.
8. Created a comparable employee group for salary testing.

The audit identified 42 repeated observations and 13 potential salary outliers. All 607 observations were retained in the primary analysis.

## Project Structure

```text
global-salary-statistical-analysis/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── processed/
│          └── ds_salaries_prepared.csv
│--ds_salaries.csv ( it has been used)
│
│
|
|──01_data_audit.ipynb
│── 02_data_preparation.ipynb
│── 03_descriptive_analysis.ipynb
│── 04_conditional_probability.ipynb
│── 05_one_sample_test.ipynb
│── 06_two_sample_test.ipynb
│── 07_chi_square_independence.ipynb
│── 08_chi_square_gof.ipynb
│── 09_sensitivity_analysis.ipynb
│── 10_managerial_synthesis.ipynb
│
└── outputs/
    ├── charts/
    └── tables/
```

The folder structure above is the recommended GitHub layout. Notebook paths should be adjusted if files are reorganized.

## Project Objectives

1. Prepare and validate the salary dataset.
2. Analyse salary distributions across experience levels.
3. Calculate marginal, joint, and conditional probabilities.
4. Compare salaries with an occupational benchmark.
5. Compare Remote and On-site salaries.
6. Examine the association between experience level and salary bands.
7. Compare observed salary proportions with a proposed HR policy.
8. Evaluate the sensitivity of the statistical findings.
9. Develop evidence-based managerial recommendations.

## Statistical Methods

The project includes:

- Descriptive statistics
- Conditional probability
- One-sample t-test
- Welch's independent two-sample t-test
- Shapiro-Wilk normality test
- Levene's test
- Cohen's d effect size
- Mann-Whitney U test
- Chi-square test of independence
- Cramér's V
- Chi-square goodness-of-fit test
- Sensitivity analysis

## Key Findings

### 1. High Salary Probability by Experience Level

A High Salary is defined as an annual salary of at least $120,000.

| Experience Level | High Salary Probability |
|---|---:|
| Entry-level | 9.09% |
| Mid-level | 20.66% |
| Senior | 61.43% |
| Executive | 76.92% |

The proportion of employees earning a High Salary increases with experience level.

### 2. One-Sample Hypothesis Test

A group of 16 U.S.-based Full-time Data Scientists from 2021 was compared against a historical occupational salary benchmark.

- Benchmark: $108,660
- Sample mean salary: $106,261.19
- t-statistic: -0.228142
- p-value: 0.822617

The test did not provide sufficient statistical evidence that the population mean salary differs from the selected benchmark.

### 3. Remote vs On-site Salary Comparison

The comparison focused on Senior, Full-time Data Engineering employees.

| Measurement | Remote | On-site |
|---|---:|---:|
| Sample Size | 58 | 16 |
| Mean Salary | $148,153.03 | $129,326.56 |
| Median Salary | $150,000 | $134,160 |

**Observed mean salary difference: $18,826.47**

Additional results:

- Welch's t-test p-value: 0.237466
- Cohen's d: 0.3883
- Mann-Whitney U p-value: 0.331119

Although Remote employees have a higher observed mean salary, the statistical tests do not provide sufficient evidence of a population mean difference at the 5% significance level.

### 4. Chi-Square Test of Independence

The analysis examined the association between Experience Level and Salary Band.

- Chi-square statistic: 183.7658
- Degrees of freedom: 6
- p-value: 5.3785 × 10⁻³⁷
- Cramér's V: 0.3891

The results provide strong statistical evidence that Experience Level and Salary Band are associated.

### 5. Chi-Square Goodness-of-Fit

The observed salary distribution was compared with a hypothetical HR planning distribution.

| Salary Band | Proposed Share |
|---|---:|
| Under $60k | 20% |
| $60k–$120k | 35% |
| $120k–$180k | 30% |
| $180k+ | 15% |

Results:

- Chi-square statistic: 6.6511
- Degrees of freedom: 3
- p-value: 0.083892

The test did not find a statistically significant departure from the proposed distribution at the 5% significance level.

The proposed proportions are hypothetical and do not represent an actual company policy.

### 6. Sensitivity Analysis

Four analytical decisions were examined:

- Increasing the High Salary threshold from $120,000 to $130,000.
- Reclassifying an ambiguous Job Family.
- Excluding potential salary outliers.
- Excluding repeated salary observations.

The Remote versus On-site mean salary difference remained positive across the examined scenarios.

All four Welch's t-test scenarios produced non-significant results at the 5% significance level.

## Managerial Recommendations

Based on the statistical findings:

1. Compare salary distributions within experience levels.
2. Avoid introducing Remote salary premiums without stronger statistical evidence.
3. Review repeated observations and unusual salary records.
4. Validate proposed salary-review targets with HR stakeholders.
5. Use larger and more comparable samples for future salary benchmarking.

## How to Run the Project

### Step 1 — Clone the Repository

```bash
git clone https://github.com/LoneCrise/global-salary-statistical-analysis.git
cd global-salary-statistical-analysis
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Run the Notebooks

Open the project in Visual Studio Code or Jupyter Notebook.

Select the Python environment and execute the notebooks in numerical order, beginning with `01_data_audit.ipynb`.

Run the notebooks from the project root so the relative dataset and output paths resolve correctly.

## Project Outputs

The project saves generated results in two main folders.

**`outputs/tables/`**

Contains statistical summaries, probability tables, hypothesis-test results, and sensitivity comparisons.

**`outputs/charts/`**

Contains salary distribution charts, boxplots, and statistical comparison visualizations.

## Limitations

The analysis uses observational salary records and cannot establish causal relationships.

Important limitations include repeated observations, unequal group sizes, custom job classifications, small subgroup samples, and hypothetical managerial assumptions.

The statistical findings should be interpreted cautiously and should not be treated as definitive compensation-policy conclusions.

## Conclusion

The analysis found strong statistical evidence of an association between Experience Level and Salary Band.

Remote employees had a higher observed mean salary in the selected comparable group, but the difference was not statistically significant.

The project demonstrates how Python and statistical methods can be used to examine salary patterns, evaluate uncertainty, and support evidence-based managerial decisions.

## Dataset Source

The dataset used in this project was obtained from Kaggle.

- **Dataset Name:** Data Science Job Salaries
- **Platform:** Kaggle
- **Dataset Creator:** ruchi798
- **Source:** [Data Science Job Salaries — Kaggle](https://www.kaggle.com/datasets/ruchi798/data-science-job-salaries)

The dataset contains information about salaries, job titles, experience levels, employment types, company locations, and remote-work arrangements in the data science industry.

The original dataset was used as the basis for this analysis. Data validation and preparation were performed before conducting the statistical tests.

### Dataset Files Used

- **`ds_salaries.csv`** — Cleaned salary dataset containing 607 records and 13 columns.
- **`ds_salaries_prepared.csv`** — Analysis-ready dataset containing 607 records and 19 columns, including additional variables created for statistical analysis.

The additional variables include Job Family, Salary Band, High Salary, Remote Band, Comparable Stratum, and Salary Outlier.

The original Kaggle dataset is credited to its creator. The statistical analysis, derived variables, visualizations, and interpretations were developed for this project.

## External Reference

U.S. Bureau of Labor Statistics — Occupational Employment and Wage Statistics, May 2021, Data Scientists (15-2051).

https://www.bls.gov/oes/2021/may/oes152051.htm

## Repository

**GitHub:** https://github.com/LoneCrise/global-salary-statistical-analysis
