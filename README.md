# Applied Statistics – Iris Dataset Analysis

This repository contains my submission for the Applied Statistics module, Winter 2026/27, as part of the Higher Diploma in Science in Computing in Data Analytics at Atlantic Technological University (ATU).

The aim of this project is to investigate the Iris dataset using Python and apply statistical methods to understand the distribution of data, identify relationships between variables and assess differences between groups. The analysis is presented in a single Jupyter notebook, with explanations of the methods used, the results obtained and their limitations.

As a civil engineer, I am interested in how statistical analysis and programming can be used alongside engineering judgement to support decision-making. This project provides an opportunity to develop these skills using a well-established dataset.

**[View the notebook](problems.ipynb)** 

## Key Findings

The main findings from the analysis are summarised below.

| Analysis | Main finding |
|---|---|
| Petal length | The overall mean is 3.758 cm, with a sample standard deviation of 1.765 cm. A single normal distribution is not a suitable representation of the combined dataset. |
| Correlation | The overall Pearson correlation is 0.9629. The correlation within each species is lower, ranging from 0.3221 to 0.7867. |
| Independent-samples t-tests | All six comparisons show statistically significant differences in mean petal length or width at a significance level of 0.05. |
| One-way ANOVA | Both tests provide strong evidence that the three species do not all have equal population means for either measurement. |
| Multiple testing | All six pairwise comparisons remain statistically significant after applying the Bonferroni correction. |

One of the main observations from this project is that analysing the complete dataset alone can conceal differences between individual groups. It is therefore important to understand the structure of the data before drawing conclusions.

## Dataset

The [Iris dataset](https://archive.ics.uci.edu/dataset/53/iris) contains 150 observations, with 50 flowers from each of three species: setosa, versicolor and virginica.

| Variable | Description |
|---|---|
| `sepal_length` | Sepal length (cm) |
| `sepal_width` | Sepal width (cm) |
| `petal_length` | Petal length (cm) |
| `petal_width` | Petal width (cm) |
| `species` | Iris species |

The analysis focuses on petal length and petal width. The dataset is loaded directly from the [Seaborn CSV file](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv) using pandas. Before carrying out the analysis, checks are performed to confirm the required columns, number of observations, number of flowers per species and absence of missing values in the required fields.

An internet connection is required to retrieve the dataset. No manual download is needed.

## Approach and Statistical Analysis

The notebook is divided into four problems, following the assessment brief. Each problem includes statistical theory, Python implementation, results and interpretation.

### Problem 1 – Exploring Petal Length

Histograms, fitted normal distributions, means and sample standard deviations are used to investigate petal length across the complete dataset and within each species. The results show that a normal distribution is more representative of individual species than the combined dataset.

### Problem 2 – Correlation Between Petal Length and Petal Width

Pearson's correlation coefficient, scatter plots and linear regression lines are used to investigate the relationship between petal length and petal width. The overall correlation is considerably stronger than the individual species correlations, partly due to differences between species.

### Problem 3 – Comparing Species Using t-Tests

Six independent-samples Welch's t-tests are performed to compare petal length and petal width between species. Welch's test is selected as it does not assume equal population variances. All six comparisons show statistically significant differences at a significance level of 0.05.

### Problem 4 – Comparing Species Using ANOVA

One-way ANOVA is performed separately for petal length and petal width to compare the three species simultaneously. The analysis also investigates Type I errors, the limitations of multiple hypothesis testing and the application of the Bonferroni correction. Both ANOVA results support the conclusions obtained from the t-tests.

## Statistical Assumptions and Limitations

The results are interpreted taking account of the following points:

- A fitted normal curve is a visual approximation and does not prove that the data is normally distributed.
- Correlation measures linear association and does not establish causation.
- The classical ANOVA assumes equal population variances, which may not hold for the Iris species. The balanced group sizes provide some robustness, but this limitation should still be considered.
- The tests assume independent observations. The sampling design cannot be verified from the CSV alone.
- The calculated 14.26% probability of at least one Type I error across three tests is an illustration assuming independent tests and true null hypotheses. The actual pairwise tests share species data and are not independent.
- Statistical significance does not by itself establish practical importance or predictive accuracy.

## Skills Developed and Practical Applications

The project has helped me develop my understanding of statistical methods and their implementation in Python, in particular data validation, data manipulation, visualisation, hypothesis testing and interpretation of results. It has also provided experience in documenting an analysis and organising it so that it can be reproduced by another user.

The methods used in this project have potential applications in my professional field of civil and geotechnical engineering, as outlined below.

| Statistical method | Potential engineering application |
|---|---|
| Descriptive statistics and distributions | Assessing the variability of soil and material properties from site investigations. |
| Correlation | Investigating relationships between measured geotechnical parameters. |
| Independent-samples t-tests | Comparing material properties from two potential borrow pits or geological units. |
| ANOVA | Comparing ground or material properties across several development areas. |
| Data validation | Identifying incomplete or inconsistent engineering datasets. |

These are examples of how the methods could be applied, rather than additional engineering analyses undertaken as part of this project.

## Running the Notebook

Python 3, Git and an internet connection are required for the setup and dataset retrieval.

1. Copy the HTTPS clone URL from the **Code** button on the GitHub repository page and run the following command using that URL:

   ```bash
   git clone <repository-url>
   cd AppStat
   ```

   If Git creates a directory with a different name, use that directory instead.

2. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

3. Activate the environment.

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

4. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Open the notebook:

   ```bash
   jupyter notebook problems.ipynb
   ```

6. Select **Restart Kernel and Run All Cells** to reproduce the analysis from beginning to end. The assessment requires the notebook to run without errors on a standard machine in three minutes or less.

## Python Libraries and Tools

| Library / tool | Purpose |
|---|---|
| [NumPy](https://numpy.org/) | Numerical calculations and fitting regression lines. |
| [pandas](https://pandas.pydata.org/) | Loading, validating, filtering and summarising data. |
| [SciPy](https://scipy.org/) | Normal distributions, correlation, t-tests and ANOVA. |
| [Matplotlib](https://matplotlib.org/) | Histograms, scatter plots and fitted curves. |
| [Jupyter Notebook](https://jupyter.org/) | Combining Python code, explanations and results. |
| Git and GitHub | Version control and documentation of project development. |

## Repository Structure

```text
AppStat/
├── .gitignore
├── AGENTS.md
├── problems.ipynb
├── README.md
└── requirements.txt
```

| File | Description |
|---|---|
| `problems.ipynb` | Main notebook containing the four statistical problems. |
| `README.md` | Project overview, findings and setup instructions. |
| `requirements.txt` | Python package requirements. |
| `AGENTS.md` | Coding-agent guidance required by the assessment brief. |
| `.gitignore` | Rules for excluding unnecessary local files from version control. |

The dataset is retrieved online and all plots are generated within the notebook. Local virtual environments and VS Code settings are not required to reproduce the analysis.

## Research and References

The analysis is supported by statistical textbooks and official Python documentation. The main sources used and their relevance to the project are outlined below. Further references are included in the relevant sections of the notebook.

| Reference | Relevance to the project |
|---|---|
| [UCI Machine Learning Repository – Iris](https://archive.ics.uci.edu/dataset/53/iris) | Dataset background and description. |
| [OpenStax – Introductory Statistics](https://openstax.org/details/books/introductory-statistics-2e) | Statistical theory and interpretation of results. |
| [SciPy – Probability distributions](https://docs.scipy.org/doc/scipy/tutorial/stats/probability_distributions.html) | Normal probability density curves in Problem 1. |
| [SciPy – Pearson correlation](https://docs.scipy.org/doc/scipy/tutorial/stats/hypothesis_pearsonr.html) | Calculation and interpretation of correlation in Problem 2. |
| [NumPy – Polynomial routines](https://numpy.org/doc/stable/reference/routines.polynomials.html) | Fitting regression lines in Problem 2. |
| [SciPy – Independent-samples t-test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) | Welch's t-test and its assumptions in Problem 3. |
| [OpenStax – One-way ANOVA](https://openstax.org/books/introductory-statistics-2e/pages/13-1-one-way-anova) | ANOVA theory and interpretation in Problem 4. |
| [SciPy – One-way ANOVA](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html) | Implementation of the F-test in Problem 4. |
| [Statistics By Jim – Post-hoc tests](https://statisticsbyjim.com/anova/post-hoc-tests-anova/) | Multiple comparisons and interpretation of ANOVA results. |

## About Me

**Hewa Orang** – Senior Civil Engineer and Higher Diploma student in Data Analytics at ATU.

My professional background is in civil and geotechnical engineering, with experience in infrastructure and renewable energy projects. I am undertaking the Higher Diploma in Data Analytics to build on my engineering experience and develop my skills in programming, statistical analysis and the use of data to support engineering decisions.

For questions relating to this project, please use the Issues section of this repository.