# Applied Statistics | Iris Data Analysis

**Python · Statistical inference · Data visualisation · Reproducible analysis**

An applied data analytics project investigating how petal measurements vary across three Iris species. The analysis combines exploratory statistics, correlation and hypothesis testing to demonstrate how raw observations can be transformed into evidence-based conclusions.

Developed as part of the **Higher Diploma in Science in Computing in Data Analytics at Atlantic Technological University (ATU)**, Applied Statistics module, Winter 2026/27.

**[View the complete analysis in Jupyter Notebook](problems.ipynb)** | [Assessment brief](https://github.com/ianmcloughlin/applied-statistics/blob/main/assessment.md)

## Project objectives

- Explore the distribution and variability of numerical measurements.
- Investigate linear relationships within and across groups.
- Select and apply appropriate statistical tests to compare population means.
- Interpret statistical significance, assumptions and multiple-testing risks.
- Present a documented analytical workflow that another analyst can reproduce.

## Key findings

| Analysis | Result | Interpretation |
|---|---|---|
| Petal length distribution | Overall mean: 3.758 cm; sample SD: 1.765 cm | A single normal distribution poorly represents the pooled observations. Species-level analysis provides more meaningful insight. |
| Pearson correlation | Overall r = 0.9629; within-species r = 0.3221–0.7867 | Aggregating groups can obscure differences in their individual relationships. |
| Welch's t-tests | All six comparisons significant at α = 0.05 | Each species pair shows evidence of different population means for both petal measurements. |
| One-way ANOVA | F = 1180.161 for length; F = 960.007 for width | Both tests provide strong evidence against equality of all three means, subject to model assumptions. |
| Multiple-testing correction | All six t-tests remain significant at a Bonferroni threshold of 0.00833 | The pairwise conclusions remain significant under conservative family-wise error control. |

A key insight is that analysing a dataset as a single population can conceal important group-level patterns. This is relevant to analytical work involving different customer segments, operational conditions, engineering materials or other heterogeneous populations.

## Analytical methodology

The notebook follows four stages, aligned with the assessment requirements.

| Stage | Methods | Outputs |
|---|---|---|
| 1. Exploratory data analysis | Histograms, fitted normal probability densities, sample means and standard deviations | Overall and species-level distributions and descriptive statistics |
| 2. Correlation analysis | Pearson's r and least-squares trend lines using `numpy.polyfit` | Scatter plots, correlation tables and interpretation of aggregation effects |
| 3. Pairwise hypothesis testing | Six two-sided independent-samples Welch t-tests at α = 0.05 | Explicit hypotheses, t-statistics, p-values, decisions and group-mean comparisons |
| 4. Multiple-group inference | Two classical one-way ANOVAs and Bonferroni correction of pairwise comparisons | F-statistics, p-values, interpretation of omnibus tests and discussion of Type I error |

Before analysis, assertions validate the expected columns, 150 observations, 50 observations per species and absence of missing values in the required fields. Numerical results are retained separately from formatted presentation tables.

### Statistical judgement and limitations

Welch's t-test is used because it does not require equal population variances. Classical ANOVA is used for the overall comparison, with its equal-variance assumption acknowledged because the species have differing sample variances. ANOVA alone does not establish which pairs differ; the pairwise tests provide that additional evidence.

The notebook also illustrates how three independent tests at a 5% significance level would produce a 14.26% probability of at least one Type I error under the global null. The actual pairwise tests share groups, so this figure is illustrative rather than an exact estimate for the Iris analysis.

Correlation does not establish causation, and a fitted normal curve does not prove normality. The findings concern population mean differences, not the accuracy of a predictive classification model.

## Skills demonstrated

| Competency | Evidence in this project |
|---|---|
| Python programming | NumPy numerical operations, pandas filtering and aggregation, loops and structured results tables |
| Data quality | Assertion-based checks of schema, completeness and group sizes |
| Statistical analysis | Distribution modelling, correlation, hypothesis testing and multiple-comparison control |
| Data visualisation | Matplotlib histograms, scatter plots, fitted curves and labelled axes |
| Analytical communication | Markdown explanations, numerical results, interpretation and limitations |
| Reproducibility | Public dataset, dependency specification, documented execution steps and a sequential notebook workflow |

## Dataset

The Iris dataset contains 150 flower observations: 50 each of *Iris setosa*, *Iris versicolor* and *Iris virginica*. It records sepal length, sepal width, petal length and petal width in centimetres, together with species labels.

The notebook focuses on `petal_length` and `petal_width`, and loads the dataset directly using `pandas.read_csv()` from the [Seaborn Iris CSV](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv). An internet connection is required to retrieve the dataset. Background information is available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris).

## Running the project

### Prerequisites

- Python 3 and Git.
- Internet access for package installation and dataset retrieval.

### Setup

1. On the GitHub repository page, select **Code → HTTPS** and copy the clone URL. Run the following, replacing the placeholders with the copied URL and cloned directory name:

   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. Create an isolated Python environment:

   ```bash
   python -m venv .venv
   ```

3. Activate the environment:

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

4. Install dependencies and launch the notebook:

   ```bash
   python -m pip install -r requirements.txt
   jupyter notebook problems.ipynb
   ```

5. Select **Restart Kernel and Run All Cells** to reproduce the analysis in order. The assessment requires execution on a standard machine within three minutes.

### Technology stack

| Tool | Purpose |
|---|---|
| [NumPy](https://numpy.org/) | Numerical calculations and regression line fitting |
| [pandas](https://pandas.pydata.org/) | Data loading, validation and summary tables |
| [SciPy](https://scipy.org/) | Probability densities, correlation and statistical tests |
| [Matplotlib](https://matplotlib.org/) | Statistical plots |
| [Jupyter Notebook](https://jupyter.org/) | Interactive execution and presentation |
| Git / GitHub | Version control and project publication |

## Repository structure

```text
.
├── .gitignore
├── AGENTS.md
├── problems.ipynb
├── README.md
└── requirements.txt
```

`problems.ipynb` contains the complete analysis. `requirements.txt` specifies dependencies, `.gitignore` defines version-control exclusions, and `AGENTS.md` provides assessment-specific coding-agent guidance. Plots are generated in the notebook and data is retrieved online. Local virtual environments and editor configuration are not needed to reproduce the analysis.

## Research and references

The analysis draws on statistical textbooks and official technical documentation. References are also provided alongside the relevant explanations and code in the notebook.

| Source | Application |
|---|---|
| [OpenStax – Introductory Statistics](https://openstax.org/details/books/introductory-statistics-2e) | Theoretical foundations for distributions, correlation and inference |
| [SciPy – Probability distributions](https://docs.scipy.org/doc/scipy/tutorial/stats/probability_distributions.html) | Fitting normal probability density curves |
| [SciPy – Pearson correlation](https://docs.scipy.org/doc/scipy/tutorial/stats/hypothesis_pearsonr.html) | Measuring and interpreting linear association |
| [SciPy – Independent-samples t-test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) | Welch's test and variance assumptions |
| [OpenStax – One-way ANOVA](https://openstax.org/books/introductory-statistics-2e/pages/13-1-one-way-anova) | Comparing group means and understanding ANOVA assumptions |
| [SciPy – One-way ANOVA](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html) | Implementing the omnibus F-test |
| [Statistics By Jim – Post-hoc tests](https://statisticsbyjim.com/anova/post-hoc-tests-anova/) | Multiple comparisons and interpretation of ANOVA |
| [NumPy – Polynomial routines](https://numpy.org/doc/stable/reference/routines.polynomials.html) | Fitting straight-line trends to paired measurements |

## About the author

**Hewa Orang** — Senior Civil Engineer and Higher Diploma student in Data Analytics at ATU.

My professional background is in civil and geotechnical engineering, including renewable energy infrastructure. I am developing my data analytics and statistical programming skills to complement engineering judgement and support evidence-based decision-making. This project demonstrates a foundation in analytical methods transferable to engineering, infrastructure and other data-driven environments.

For technical questions about this project, use the repository's Issues section.
