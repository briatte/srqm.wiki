# SRQM: Frequently Asked Questions (revised draft edition)

Dear all,

My agenda got a bit shaken up (sorry), and some questions reached me as late as tonight, but here's the promised FAQ on the revised draft.

__Important__: do not email your papers (or share the template with me on Google Docs). We will deal with that in class.

## Could you show us again that table with all the commands, readings, etc.?

Yes: <https://github.com/briatte/srqm/wiki/synopsis> (copied from the last FAQ).

## Where again do we stop in the paper template? (updated)

Follow the revised template. You need to revise the first pages and fill in the "Results" section. "Discussion" and "Conclusion" can wait.

## Which do-files should be our main inspiration for the second draft?

This depends on how far you have gone through with the course material:

* If you have studied enough about regression models by reading from the textbook and by drafting your own regressions as we have in the last weeks, then use the most recent do-files.
* If you need more time to run regressions on your data, stick with Sections 10 and 11 (on correlation) of the Stata Guide, and use the do-files from Weeks 6-8 primarily.

Earlier do-files are relevant to correct your code on data preparation.

## So when exactly do we need to run association tests?

Be sensible: significance testing is required when you need to test the significance of an association. Use statistical machinery only when you have cleared up the substantive significance of what you are doing or trying to achieve. You might need to run association tests to answer basic questions about your data, as in the following examples:

* If your DV is a continuous measure of trust in the police and you have a strong hypothesis about the influence of nationality on that measure, then a t-test of average trust between foreign-born and country-born residents is appropriate.
* If your DV is a binary measure of gun ownership and you have a strong hypothesis about the influence of gender on that measure, then a proportions test of gun ownership by gender group is appropriate (odds ratios are also appropriate).

Last, if your DV is coded as (or has been recoded to) meaningful categories and you have a strong hypothesis about its association with another categorical variable, then a Chi-squared test is appropriate (that is, under the conditions summarized in the Stata Guide, Section 10).

So really, the three conditions to run a significance test in your do-file are:

1. You know what you want to measure with the test.
2. You know how the test works at the statistical level.
3. You know how to code the test.

Long story short: run only what you feel confident in interpreting. Significance testing is useful for exploratory purposes: they serve to quantify relationships of particular interest to your research project. You have examples of that in the course do-files. The more tests you run, the better you will know your data before you finally throw it into regression models.

As usual, do not publish every association test that you run. Do not run trivial significance tests for which there is no meaningful interpretation. Again, work substantively: decide what you want to observe and measure, and then reach for the appropriate tool in your statistical toolbox. What the revised draft really assesses is how much sense the data make to you.

## Shall we associate independent variables together?

The answer is in the comments above: if it makes sense in your project, there is no reason why not to. The names that you give your variables (DV, IV) are just that: names that correspond to the role they play in your analysis. Significance tests are neutral to these: what counts is that you use the right test based on how the variable is measured.

## What about correlation and simple linear regression?

The same principles apply: use them for exploratory purposes when your data justify it. Publish the correlation and scatterplot matrixes as shown in the paper template. Do not publish simple regression results: publish multiple regression results instead, where you control for the respective effect of each predictor (each IV included in the model).

## Can we proceed directly to multiple regression?

Yes, if you feel confident that you can, and if you have a good grip over your data (if you do not, it will show in your -lack of- interpretation of the regression models). Groups who publish draft regressions in their revised draft get early feedback on them. Groups who are working with logistic regression have more work to do and will also get brownie points for that.

There are three levels of achievement at the stage of the revised draft:

1. Groups that are not advanced yet to run regression models: stick with association tests, as long as they are meaningfully conducted.
2. Groups that are advanced enough to run linear regression models: publish your correlations, quickly look at simple regressions, and go for it.
3. Groups that want to give logistic regression a try: run linear regressions first, and then try one logistic model.

In all cases, work as hard as possible on interpretation. Your will get credit for it, and it will prepare you to the final paper.

## When do we use transformed (esp. logged) variables?

When linearity is required, as with the t-test, correlation and therefore linear regression. We will come back to this in the last sessions, when we go deeper into interpreting regression. We will especially come back to the interpretation of log-coefficients.

## What are 'baseline' models and 'control' variables?

These are the essential starting points of your analysis: with survey data, it often means running a regression model of your DV against sociodemographic indicators alone (age, sex, household composition), and then adding other predictors like religiousness or political views, for instance. For a country-level analysis, it might include just the DV and GDP per capita.

## Can we add and/or suppress predictors or hypotheses?

Of course. Acknowledge changes when it makes sense for the reader to understand how you amended your research design. Do not eliminate all variables with negative results: see the example below to understand how to interpret negative results or falsified hypotheses.

## Can you provide an example of a revised draft?

Yes. Let's assume that you are working on confidence in the Algerian presidency, using WVS 2000 data. Your main hypothesis is that confidence has decreased in recent years, with the youth being more likely to distrust the presidency, especially among the most religious.

	use data/wvs2000 if v160q < 0 & v160q < 9, clear
	fre v160q

We'll start by measuring the average age in two groups: "trust a great deal / trust a lot" vs "trust not very much / no trust at all".

	gen notrust = (v160q > 2)
	ttest v225, by(notrust)

Respondents who trust the presidency are on average three years older than those who do not (p < 0.01). Let's now assess if men and women (dis)trust the presidency in equal proportions.

	gen female = (v223 == 2)
	prtest notrust, by(female)

There is no significant difference, so we will keep gender in our regression model but avoid commenting on its crosstabulation with the DV. Let's now see if religion plays a role.

	replace v9 = . if v9 == 9 
	tab v160q v9 if v9 < 9, row nof chi2

Again, no significant difference appears either in the row percentages or in the Chi-squared test, but perhaps that effect will become clear only after controlling for age differences.

	reg v160q v225 i.female i.v9

It now becomes clear that a low level of religiousness increases your distrust in the presidency, counter our initial hypothesis. However, that category holds only 11 observations, which means either that it concerns a very small fraction of the Algerian population, or that we are making a Type I error (probably the latter). The positive effect of age is trivially small.

What have we learnt so far? Independently of age and sex, religiousness on its own has no critical effect on trust in the presidency for our sample of Algerian respondents. A logistic model is more appropriate at that stage, and we want to add city size to control for geographical residence, assuming urban populations are more defiant of the presidency:

	recode v241 (2/5 = 1 "below 50k") (6 = 2 "50k-100k") (7 = 3 "100k+"), gen(city)
	logit notrust v225 i.female i.v9 i.citysize, or

Our last hypothesis was wrong, because the effect is more complex than expected: rural areas are more supportive of the presidency, but smaller cities are more defiant of it than larger ones. This might be explained by running additional models that take education and household income into account.

This example shows how to combine tests and regression models. Note how formulating wrong hypotheses or getting insignificant results is not an issue for interpretation. For an example with a continuous DV that also uses correlations and simple linear regressions, run the course do-files on fertility and education as a sequence.

## Shall we submit a 'Feedback' section again?

Yes. You should write a few lines on how your revised draft went overall, and ask any questions that you are left with. Number the questions for convenience. I will do my best to answer everything in my feedback. This is how you get the best feedback from me (adapted from the last FAQ).

## This is harder than ever!

Indeed. There is no checklist on what you need to do at that stage: you really need to do what is useful to your project. This means selecting from various techniques, and adopting a substantive, interpretive perspective on their results. Just running as many tests as you can while focusing only on p-values is common, but wrong. Reasoning is essential at that stage.

Of course, reading from the textbook, following advice from the Stata Guide and replicating course do-files will make your work simpler and more meaningful than trying to navigate blindly through the instructions.

Hope this helps!

Best wishes,

François

P.S. Remember to email with the "SRQM:" prefix in your subject. _Not_ "SQRM" (copied from the last FAQ).
