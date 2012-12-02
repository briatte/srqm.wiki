- add exp() and lowess, remove rvpplot and finalize slides for week8
- move readings from F+T to previous session (read in advance)

## Week 9

% http://www.kenbenoit.net/courses/iqrm/IQRM_Week7_Comparing.pdf
% http://personalpages.manchester.ac.uk/staff/mark.lunt/stats/4_Hypothesis_testing_and_power/practical.pdf
% http://gabrielr.bol.ucla.edu/soc210a_f09/w6.pdf
% http://gabrielr.bol.ucla.edu/soc210a_f09/w7.pdf
% http://faculty.washington.edu/cadolph/321/321lec8.pdf

## Week 11

// http://www.stata.com/capabilities/logistic-regression/
// http://data.princeton.edu/wws509/stata/c3s8.html
// predict pearson resid: rsta
// collin instead of vif?
// lroc: http://personalpages.manchester.ac.uk/staff/mark.lunt/stats/7_Binary/slides.pdf
// ... and http://people.umass.edu/~biep640w/pdf/5.%20%20Logistic%20Regression%20Diagnostics.pdf

    cap net install collin, from("http://www.ats.ucla.edu/stat/stata/ado/analysis/")

## Emails

1. A0 setup: bring laptop and empty USB key
2. A1 feedback and grade
3. A2 feedback and grade
4. A3 feedback and grade

* * *

## A1-A3

[rewrite three sections informed by the draft template, which should merge with the cheat sheet; add instructions in section introduction.]

A1:

- scientific format (intro)					-- new: draft general statement

	- form full sentences; do not abbreviate "have not" to "haven't"
	- cite full sources in footnotes, using any standard bibliographic style
	- do not cite variable names or other code fragments in your text
	
- data description (data & methods)			-- new: sources, sample size, table

	- do not include any technical detail on recoding, except DV transformation or reverse coding in a footnote 
	- your table should fit on one page, or move to the appendix with running headers; use 0/1 digit precision
	- fully reference the data source in one footnote; limit description to essentials: actual sample size, design

- [provisional] results: 					-- new: frequencies and distributions

	- briefly comment all results in the do-file; comment selected findings in the text
	- use spineplots or scatterplots for visual interactions; include only most striking plot
	- compute 95% CIs for the mean DV across groups to check for overlap

- [provisional] discussion:					-- new: draft hypotheses

	- discuss the implications of the distribution and frequencies of the IVs on your preliminary hypotheses
	- discuss how confident you are in your choice of predictors after analyzing the variable distributions
	- discuss further ideas, coding problems and any other difficulties; number your issues

A2:

- scientific format (intro) 				-- revised: draft general statement and hypotheses
- data description (data & methods, 1)		-- revised
- [provisional] results:					-- revised: significance tests, simple regression
- [provisional] discussion:					-- revised: new general statement and hypotheses

A3:

- scientific format (intro) 				-- finalized: general statement and hypotheses
- data description (data & methods, 1)		-- finalized
- results:									-- finalized: multiple regression model
- discussion:								-- finalized: conclude

* * *

## Content

variables
=========

measurements: metric (units), ratios (per capita), indexes
scale: low or high dimensional, meaningful or indicative; source

categorical variables (discrete with finite values; ordinal, interval, nominal): 1234 -- freq, cum freq
continuous (count if positive integer, ratio): (0)12345.... -- summ, quantiles
dummies (dichotomous outcome with binary coding): 01 -- mean=freq

recodings
=========

- recoding missing values, reverse scaling
- recoding variable type: con to cat, cat to cat, cat to dummy
- plots

--> s.3: show interactions with gr dot, gr hbar, spineplot

distributions
=============

- stats: summ and freq
- dv & ci: normality and transformation
- plots

--> s.4: show interactions with hist, gr hbox, serrbar