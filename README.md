# Applied Statistics

This repository contains my submission for the Applied Statistics module.
The project is written in Python and presented in a single Jupyter notebook,
`problems.ipynb`.

The notebook analyses the Iris flower dataset using descriptive statistics,
correlation, independent-samples t-tests and one-way ANOVA. It loads the
dataset directly from the Seaborn data repository.

## Quick Look

- Click on [problems.ipynb](problems.ipynb) in this repository to view the notebook in GitHub's static preview.
- View and run the notebook in [Google Colab](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPOSITORY/blob/main/problems.ipynb).
- View the notebook using [nbviewer](https://nbviewer.org/github/YOUR_USERNAME/YOUR_REPOSITORY/blob/main/problems.ipynb).

**Before publishing:** Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` in the
Colab and nbviewer links with your GitHub username and repository name. These
links assume that the repository is publicly accessible.

## Running the Notebook

To run `problems.ipynb` on your computer, follow these steps:

1. Install [Git](https://git-scm.com/) and clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   cd YOUR_REPOSITORY
   ```

2. Ensure [Python](https://www.python.org/) is installed. You can install
   Python directly or use a Python environment manager such as
   [uv](https://docs.astral.sh/uv/) or
   [Anaconda](https://www.anaconda.com/download).

3. Create a virtual environment (recommended):

   ```bash
   python -m venv .venv
   ```

4. Activate the environment:

   **Windows PowerShell**

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS / Linux**

   ```bash
   source .venv/bin/activate
   ```

5. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

6. Open the Jupyter notebook:

   ```bash
   jupyter notebook problems.ipynb
   ```

7. In Jupyter, select **Restart Kernel and Run All Cells** to reproduce the
   tables, statistics and plots in order.

The notebook loads the Iris dataset directly from the Seaborn data repository
using `pandas.read_csv` and the [public CSV URL](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv):

```python
data_url = "https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv"
iris = pd.read_csv(data_url)
```

An internet connection is required to run the notebook.

## Dependencies

The analysis uses the following Python packages, all of which are permitted
by the module's requirements:

| Package | Purpose |
|---|---|
| [NumPy](https://numpy.org/) | Numerical calculations and fitting straight lines |
| [pandas](https://pandas.pydata.org/) | Loading the dataset and producing summary tables |
| [SciPy](https://scipy.org/) | Correlation, probability distributions, t-tests and ANOVA |
| [Matplotlib](https://matplotlib.org/) | Histograms, scatter plots and fitted curves |

[Jupyter Notebook](https://jupyter.org/) is used to open and run the analysis.

Package installation is intended to be handled through `requirements.txt`.
No external Python packages outside the module's permitted list are used by
the notebook.

## About the Notebook

The notebook answers four problems in the order given in the assessment.
Each problem begins with the original problem statement, followed by
numbered subsections, commented code, results and an explanation of the
findings.

### Problem 1: Exploring Petal Length

This problem examines the distribution of `petal_length` for all 150 flowers
and separately for the three Iris species: setosa, versicolor and virginica.
It includes:

- A histogram of all petal lengths with a fitted normal distribution.
- Separate histograms and normal curves for each species.
- The mean and sample standard deviation for the full dataset and each species.
- A comparison of the distributions and whether a normal model is reasonable.

**Main finding:** The pooled petal lengths are not well represented by a
single normal distribution because the species have different typical petal
lengths. A normal curve is a more reasonable approximation within each species.

### Problem 2: Correlation Between Petal Length and Petal Width

This problem investigates the linear relationship between `petal_length` and
`petal_width` using Pearson's correlation coefficient. It includes:

- The overall Pearson correlation for all 150 flowers.
- A scatter plot with a fitted regression line.
- Separate correlations, plots and fitted lines for each species.
- An explanation of why the overall and within-species relationships differ.

**Main finding:** There is a very strong positive correlation across all
flowers (approximately **0.963**), but the correlations within individual
species are weaker and vary considerably.

### Problem 3: Comparing Species Using t-Tests

This problem compares each pair of species for both petal length and petal
width. It carries out **six independent-samples Welch t-tests** in total:

- Setosa vs versicolor.
- Setosa vs virginica.
- Versicolor vs virginica.

For each comparison, the notebook states the hypotheses, calculates the
t-statistic and p-value using `scipy.stats`, applies a significance level
of **0.05**, and presents the outcome in a results table.

**Main finding:** All six comparisons show statistically significant
differences in the mean measurements at the 5% significance level.

### Problem 4: Comparing the Species Using ANOVA

This problem performs a **one-way ANOVA** separately for petal length and
petal width, comparing all three species simultaneously. It includes:

- Null and alternative hypotheses for each ANOVA.
- F-statistics, p-values and decisions at a significance level of 0.05.
- An explanation of what ANOVA can and cannot identify about individual species.
- A discussion of Type I errors and why multiple pairwise tests increase the
  risk of false positives.
- A comparison of the conclusions from ANOVA and the t-tests in Problem 3.

**Main finding:** Both ANOVAs indicate strong evidence that the species do
not all have equal population means. ANOVA establishes an overall difference,
while pairwise comparisons are needed to identify the species pairs involved.

The notebook includes references to the Iris dataset and the documentation
for the statistical and plotting methods used.

## Help and Support

For questions about running the notebooks or understanding the analysis, open
an issue in this repository.

## Maintainer

**Hewa** maintains this assessment repository.

I am a final-year student on the Higher Diploma in Science in Computing in
Data Analytics. This assessment applies statistical techniques in Python
to a real dataset, combining calculations, visualisations and interpretation.
