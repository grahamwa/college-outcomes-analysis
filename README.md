### College Outcomes Analysis

This is our final project for SYS 2201 at UVA (Fall 2026). We wanted to know whether you can predict how a college's students do, in terms of graduation rates and earnings, from basic facts about the school like cost, size, and admission rate.

What surprised us most was how little public vs. private mattered. Private nonprofit colleges cost about $55,000 a year on average and public ones about $26,000, but median earnings 10 years after enrolling were almost the same ($59,600 and $59,300). The share of students on Pell Grants, the cost, and the state a school is in all told us more.

![Model results](model_results.png)

### Data

We used the College Scorecard institution file from the U.S. Department of Education. It starts with 6,272 schools and 3,379 columns. We kept public and private nonprofit schools that are open, mostly grant bachelor's degrees, and had no missing values in the columns we needed. That left 1,509 schools.

![Correlation heatmap](correlation_heatmap.png)

### Predicting earnings

For earnings we used linear regression, which gives each variable a weight and adds them up to get a prediction. Our first version only used admission rate, enrollment, and public/private, and it explained about 31% of the variation in earnings on the test set. Adding cost, Pell Grant share, and open admission got it to 51%. We also tried taking the log of cost and adding an interaction term, but that did slightly worse (48%).

The best version added the state each school is in and reached 59%. Since that adds around 50 new variables, we switched to ridge regression, which keeps the weights small so the model doesn't overfit.

### Predicting graduation rates

For graduation rates we used a random forest to sort schools into above or below the median. A random forest builds a lot of decision trees on random samples of the data and has them vote.

With the same three starting variables it got 70% accuracy on the test set. Adding cost and Pell Grant share brought it to 79%, and Pell Grant share turned out to be the most important variable. Deeper trees got 81% on the test set but dropped from 80% to 79% in cross-validation, so we don't think they were really better.

### Limitations

This is observational data, so none of it shows that a college caused its students' outcomes. Our best earnings model still misses about 41% of the variation, probably in part because we didn't include what students major in. Cost is the average cost of attendance, not what people pay after grants. Dropping schools with missing data also means small schools are underrepresented. Finally, we calculated the median graduation rate before splitting the data, which leaks a little information into the test set.

### Running it

Download the institution-level file from https://collegescorecard.ed.gov/data/ and save it as `Most-Recent-Cohorts-Institution.csv` in the same folder as the notebook. You'll need pandas, numpy, seaborn, matplotlib, and scikit-learn. Then run `college_outcomes_analysis.ipynb` from top to bottom. A newer version of the data may give slightly different numbers.

### Team

Graham Fox, Ryan Reid, Brendan Pope, Austin Clayton, Matthew Kamon

We used Claude and Gemini to help choose variables and learn code syntax.
