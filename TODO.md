- debug c:\ado\plus writing error 699 (err no)
- slides: papers on ESS and QOG?
- redeploy [[srqm]] command

## Slides
1. intro
  a. gen
  b. course
  c. setup
2. building a data workflow
  a. stata code
  b. data
  c. distributions: su, hist, etc.
  -- A1
3. hypothesis testing
  a. ci
  b. ttest, prtest
  c. tab, chi2, tabchi tabodds
  d. corr
  -- A2
4. regression modelling
  a. linear
  b. nonlinear
  c. interactions and margins
  d. diagnostics and extension
  -- A3

## Emails

1. A0 pre: bring laptop and empty USB key
2. A0 post: setup, delegates, deadlines
3. A1 pre (+ personal)
4. A1 post
5. A2 pre
6. A2 post (+ personal)
7. A3 pre
8. A3 post (+ personal)

Total: approx. 12 with extras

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

## Goals

Ideally, students will learn how to use the following core commands and their twins (e.g. `keep` and `drop`):

- s.1: introduction
- s.2: `lookfor`, `d`, `svyset`, `count`, `if`, `drop`
- s.3: `fre`, `su`, `tab`, `recode`, `replace`
- s.4: `hist`, `symplot`, `pnorm`, `gladder`, `ln`
- s.5: [review]; `spineplot`, `ci`, `outreg2`
- s.6: `ttest`, `prtest`, `chi2 V`, `tabchi`, `tabodds`
- s.7: `sc`, `corr`, `gr mat`, `mkcorr`
- s.8: `reg`, `logit`, `predict`, `rvfplot`
- s.9: [review]; `i.`, `c.`, `#`, `outreg2`
- s.10: `beta`, `margins`, `marginsplot`
- s.11: [review]; `vif`, `rvpplot`
- s.12: `bootstrap`, `cluster`, `D.`
