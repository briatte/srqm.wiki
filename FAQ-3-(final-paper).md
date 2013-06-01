# SRQM: Frequently Asked Questions (final paper edition)

Dear all,

Here's the FAQ for the final paper. Some questions are about revising your previous draft. Others are about adding regression models to your work. The last questions cover grading.

You can also take a look the [first draft FAQ][a1] and the [revised draft FAQ][a2].

[a1]: https://github.com/briatte/srqm/wiki/First-draft-FAQ
[a2]: https://github.com/briatte/srqm/wiki/Revised-draft-FAQ

* * *

## How much rewriting must we do for the final paper?

The presence of variable names or other technical matter is an indication that you need to rewrite a paragraph before publishing it. See examples of good write-ups in the example papers.

## How important are style, section and paragraph limits?

All are very important. Your final grade will reflect your ability to manage a project under a strict write-up protocol, which is common in many professional environments.

## Can we remove some of our previous draft code?

Yes: remove any recode that you did not end up using, and remove graphs that did not produce anything worth analyzing. Keep all association tests and regression models.

* * *

## How many predictors can we include in our model(s)?

You can include any number of variables in a linear (or logistic regression), but each predictor should be backed up by a theoretical intuition (expressed in one of your hypotheses).

Beware of running "kitchen sink" regressions where you throw a large number of (often collinear) variables. This will result in flat (i.e. null) coefficients and variance inflation issues.

## Can we fall back from logistic to linear regression?

If your DV is better modelled as a binary outcome, try logistic regression after checking Feinstein and Thomas (first parts ch. 12 and ch. 13). Have a look at the do-files that use `logit`.

If this happens to be too much work, go back to the original coding of the DV (e.g. a 4-pt or 10-pt scale) and run linear regressions with it, using `reg`. Mention your decision in the paper.

## What shall we focus on when analyzing a model?

Analyzing a model is 10% efficacy, 60% coefficients and 30% diagnostics.

- Efficacy: the predictive efficacy of your model, measured in the unit of the DV by the RMSE. Highly efficient models will also display high R-squared values.
- Coefficients: the marginal, independent effects of each predictor on the DV. Determine statistical significance from the 95% CIs next to the p-values.
- Diagnostics: the distribution of the residuals, the variance inflation factors of the predictors, and the detection of outliers with standardized residuals.

This basically means that, unless you have anything truly valuable to observe about the predictive efficacy of your model, you should be focusing on interpreting coefficients and diagnostics.

## What do you mean by a 'substantive reading' of a model?

Guess which statements are substantive and which are not (two of each):

- "The coefficient of variable `v1` is -3.7784 and is significant (P=0.000)".
- "Model 3 shows that religious freedom has negligible, near-null effects on trade regulation in this sample".
- "Given the high R2, the model is great."
- "With reasonable uncertainty (p < 0.05), a rise in five years of female education is expected to lead to an average 25% drop in the birth rate".

"Substantively" means that the reader is learning something about your theory through your model results, rather than reading some sort of fact sheet of what he can read in the code.

## How can we try different model specifications?

Specification is the calibration work that you do on a model to make it useful for analysis and robust to the data. Here are some examples:

- Democracy can be measured in binary and in continuous forms. Does your choice of measurement matter for the results of your model? Try each predictor in two different models.
- With survey data, if you are using political or religious views as predictors, try modelling your DV without them, using only sociodemographics, then add them to a second model.

The two common ways of specifying a model at your level of analysis are:

- trying different variables measuring the same thing, to see if the model resists to slightly different measurements
- trying different combinations of variables, to assess whether "augmented models" with lots of predictors really improve a "baseline" model with core, structural predictors

You can also add interactions, as covered below.

## Why should we publish only unstandardized coefficients?

Unstandardized coefficients are interpretable from the natural metric of your variables: a change in 1 unit of your IV is associated to a change in \beta of your DV.

Since they use different scales, unstandardized coefficients cannot be compared to each other. Standardized coefficients might help with that, since they use the same (standardized) metric.

The use of standardized coefficients is debatable: if your variables have very different standard deviations (i.e. different variance), standardized coefficients are unreliable.

## How should we interpret logged coefficients?

There are four possible answers, depending on what is logged in your equation: it might be the DV (log-lin), or one or more IV(s) (lin-log), or both (log-log).

1. In log-lin models, 
2. In lin-log models, 
3. In log-log models, everything is proportionate: a 1% variation in the IV is associated to a 1% variation in the DV.

## It's all insignificant! How can we 'rescue' a model?

Models that control for everything possible by using "large-effects predictors" are likely to fail at both the statistical and interpretive level. Here's how to recalibrate these models:

- Check your measurements. Select predictors (i.e. independent variables) that can be meaningfully interpreted in sensical units.
- Check your predictors. Check the VIF of your predictors to assess whether some of them are collinear. If you detect highly redundant measures, use only one.
- Check your interactions. If two variables measure different things but show high VIF, try to model their interaction, as shown in `week9.do`.

* * *

## What are the top five mistakes to avoid on the final paper?

1. Missing the deadline
2. Submitting the paper in another format than PDF and/or code in another format than .do plain text 
3. Going over paragraph limits (often combined with next item)
4. Inordinate amounts of technical terms (variable names) and/or figures
5. Sloppy formatting of footnotes, tables and references

## How should we submit the final paper and Stata code?

- Use an email subject of the form "SRQM: Final paper, [Groupname]".
- Attach the paper in PDF format and the code as a Stata .do do-file.
- Copy your partners to the email and send it to me by the deadline.

## What is Gist (cited in footnote of the paper template)?

Gist is a code-sharing platform; go to <https://gist.github.com/>, create a Gist entry with your code, add a little description, save, and copy-paste the link to the Gist in your paper.

Sharing your code as a Gist is optional. Attach your code to your final paper whatever you decide to do. You need not register with GitHub to use their Gist service anonymously. 

* * *

Hope this helps!

Best wishes,

François
