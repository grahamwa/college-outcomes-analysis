# What college characteristics predict graduation rates and earnings?

An analysis of 1,509 U.S. four-year colleges using Python, regression, and random forests.

**Main finding:** Private nonprofit colleges cost more than twice as much as public ones on average (about $55,000 vs. $26,000 a year), yet their former students earn nearly the same 10 years after enrolling (about $59,600 vs. $59,300). The share of lower-income students, cost, and location told us more about outcomes than whether a college is public or private.

![Model results](model_results.png)

## Questions
1. How are graduation rates and student debt distributed, and how do they relate to cost, admission rate, and size?
2. Do outcomes differ between public and private nonprofit colleges?
3. Can a college's characteristics predict median earnings 10 years after enrollment?
4. Can they predict whether its graduation rate is high or low?

## Data
The data is the U.S. Department of Education's [College Scorecard](https://collegescorecard.ed.gov/data/) institution file. We narrowed 6,272 institutions and 3,379 variables to 1,509 open, mainly bachelor's-granting public and private nonprofit colleges with complete data.

![Correlation heatmap](correlation_heatmap.png)

## How the models work

**Linear regression (predicting earnings).** The model gives each characteristic a weight and adds them up to estimate a college's median earnings. R² is the share of the variation in earnings it explains, where 1.0 would be perfect. Our best version used ridge regression, which shrinks the weights so that adding many state variables doesn't cause overfitting.

**Random forest (classifying graduation rates).** The model builds many decision trees, each on a random sample of the data, and combines their votes. We used it to label each college as above or below the median graduation rate.

We tested both on colleges held out from training and checked them with 5-fold cross-validation (CV).

## Results

| Earnings model | Test R² | CV R² |
|---|---|---|
| 1. Admission rate, size, public/private | 0.31 | 0.29 |
| 2. Adds cost, Pell Grant share, open admission | 0.51 | 0.52 |
| 3. Uses log of cost, adds an interaction term | 0.48 | 0.50 |
| **4. Ridge regression with state** | **0.59** | **0.57** |

| Graduation rate model | Test accuracy | CV accuracy |
|---|---|---|
| 1. Admission rate, size, public/private | 70% | 74% |
| **2. Adds cost and Pell Grant share** | **79%** | **80%** |
| 3. More trees (300) | 80% | 80% |
| 4. Deeper trees | 81% | 79% |

- **Better information helped more than extra complexity.** Adding cost, Pell Grant share, and state produced the real gains.
- **The simpler random forest is the better choice.** Deeper trees scored slightly higher on the test set but not in cross-validation.
- **Pell Grant share mattered most for graduation rates,** with about 44% of feature importance. Cost was next, at about 30%.

## Limitations
- These are patterns across colleges. They don't show that a college caused its outcomes, and they don't predict results for individual students.
- The best earnings model leaves about 41% of the variation unexplained. Field of study, which we didn't include, is a likely reason.
- Cost is the average cost of attendance, not what students pay after grants.
- Dropping colleges with missing data underrepresents small ones.
- We set the high/low graduation cutoff using all the data before splitting it, which leaks a little information into the test.

## Run it
1. Download the institution-level file from [College Scorecard](https://collegescorecard.ed.gov/data/) and name it `Most-Recent-Cohorts-Institution.csv`.
2. Put it in the same folder as `college_outcomes_analysis.ipynb`.
3. Install the packages: `pip install pandas numpy seaborn matplotlib scikit-learn`
4. Run the notebook from top to bottom. Results may differ slightly with a newer data file.

## Team
This was a team project for SYS 2201 at the University of Virginia, Fall 2026.

- **Graham Fox:** research questions and machine learning configurations
- **Ryan Reid:** data cleaning, visualizations, and machine learning models
- **Brendan Pope:** write-ups and code support
- **Austin Clayton:** machine learning configurations and notebook cleanup
- **Matthew Kamon:** notebook cleanup and executive summary

We used Claude and Gemini to help choose variables and learn code syntax. Claude also helped write this README.
