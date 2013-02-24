# Slides

This is my own little draft synopsis. The handbook readings are shown on the [course website](http://f.briatte.org/teaching/quanti/).

1. Introduction (24 slides): the topic, the course, setup
2. Datasets (25 slides): data structures and dataset exploration
3. Variables (7 slides): variable types and recodes
4. Distributions (15 slides): measures of central tendency and dispersion, normal distribution
5. First draft ( slides): instructions
6. Comparison ( slides): __feedback #1, bivariates 2/2__
  - Significance
  - *t*-test
  - Chi^2
  - Practice
7. Correlation ( slides): __bivariates 2/3, OLS 1/2__
  - (review): sig. tests
  - Correlation
  - Exporting the matrix
  - Practice

Next is draft:

8. Regression ( slides): __OLS 2/2, multiple regression 1/5__
  - (review): model
  - 8.2 OLS
  - 8.3 `reg` output
  - 8.4 __Draft 2__
9. Interactions ( slides): __draft #2, multiple regression 2/5__
  - 9.1 (theory) linear model
  - 9.2 dummies
  - 9.3 beta coeffs
  - Draft #2
10. Linear ( slides): __feedback #2, multiple regression 3/5__
11. Logistic ( slides): __multiple regression 4/5__
  - 10.1 (theory) logistic model
  - 10.2 `logit` model
  - 10.3 `margins`
  - 10.4 readings: SG 7.1
12. Specification ( slides): __final paper, multiple regression 5/5__
  - (review): regression models
  - Residuals (`rsta`)
  - Interactions (`vif`, `collin`)
  - Readings: SG 6.2 and 7.2

## Stata Guide v.2

- Introduction (logistics, setup)
   - Stata Guide (1) session 1
- Part I: Data visualization (univariate; 2--4)
   - Stata Guide (2) sessions 2 and 3: datasets and variables
   - Stata Guide (3) sessions 4 and 5: distributions and normality
- Part II: Hypothesis tests (bivariate)
   - Stata Guide (4) session 6: means and proportions
   - Stata Guide (5) sessions 7 and 8: correlation and least squares
- Part III: Regression models (multivariate)
   - Stata Guide (6) sessions 9 and 11: linear regression
   - Stata Guide (7) sessions 10 and 12: logistic regression
- Paper instructions
   - Stata Guide (8) sessions 5, 9 and 12: paper guidelines

## Wiki

Find a way to migrate wiki pages where it makes most sense:

* R to `ida`
* Stata to `srqm`
* else to website (incl. data, viz, math, stats books)

## Misc.

- add exp() and lowess, remove rvpplot and finalize slides for week8
- move readings from F+T to previous session (read in advance)

## For Part II

- http://www.kenbenoit.net/courses/iqrm/IQRM_Week7_Comparing.pdf
- http://personalpages.manchester.ac.uk/staff/mark.lunt/stats/4_Hypothesis_testing_and_power/practical.pdf
- http://gabrielr.bol.ucla.edu/soc210a_f09/w6.pdf
- http://gabrielr.bol.ucla.edu/soc210a_f09/w7.pdf
- http://faculty.washington.edu/cadolph/321/321lec8.pdf

## For Week 10, beyond OLS (1) logistic

- http://www.stata.com/capabilities/logistic-regression/
- http://data.princeton.edu/wws509/stata/c3s8.html

1. predict pearson resid: rsta
2. collin instead of vif?
3. lroc
4. ologit

- http://personalpages.manchester.ac.uk/staff/mark.lunt/stats/7_Binary/slides.pdf
- ... and http://people.umass.edu/~biep640w/pdf/5.%20%20Logistic%20Regression%20Diagnostics.pdf

    cap net install collin, from("http://www.ats.ucla.edu/stat/stata/ado/analysis/")

## For Week 12, beyond OLS (2) count models

- http://www.dartmouth.edu/~blnchflr/papers/02_sjoe002.pdf
- http://www.ats.ucla.edu/stat/stata/dae/nbreg.htm
- http://www.soc.umn.edu/~knoke/pages/NotesS8811_LogisticRegression2011.pdf
- http://data.princeton.edu/wws509/stata/overdispersion.html

## Emails

(The notes for each should be part of slides 1, 5, 9, 12.)

1. A0 setup: bring laptop and empty USB key
2. A1 feedback and grade
3. A2 feedback and grade
4. A3 feedback and grade