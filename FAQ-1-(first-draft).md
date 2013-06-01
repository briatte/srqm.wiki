# SRQM: Frequently Asked Questions (first draft)

Dear all,

As promised, here's the FAQ on your first draft. I have rephrased the questions from the original ones.

__Important__: make sure to read the previous email about group shortnames and using the paper template!

## Could you show us again that table with all the commands, readings, etc.?

Yes: <https://github.com/briatte/srqm/wiki/synopsis> (subject to modifications throughout the semester).

## Where again do we stop in the paper template?

You _should_ stop at page 2. The following parts are undergoing revision to better fit your projects.

## Do we need to share the Google Doc with you?

No. At least not _yet_. Just upload the PDF version to the ENTG for now.

## Should the independent variables also be continuous, or can they be categorical?

Your dependent variable can be two things:

* continuous or pseudo-continuous, approximately normally distributed (Stata Guide, Sec. 9) -- easy mode
* categorical, in which case it will have to be recoded as a dummy at a later stage -- harder mode

Your independent variables can be anything at all as long as you encode them properly (Stata Guide, Sec. 8).

## Can we subset the QOG dataset to just a few countries?

Subsetting to only a handful of countries would be like running a survey on just a handful of people, so no.

(Always maximize sample size. You can discriminate some countries by creating a dummy variable, though.)

## What exactly should we put into the 'Feedback' section of our paper?

You should write a few lines on how your first draft went overall, and ask any questions that you are left with.

Examples:

1. Line ... does not work, but we cannot find out why.
2. Isn't there a mistake page 139 of the QOG Codebook? (Hint: yes.)
3. Could you check the recoding at line ...?
4. The QOG variable ... was measured in 1980. It is alright to use it? (Usually: yes.)

Number the questions for convenience. I will do my best to answer everything in my feedback.

## What is the quickest way to subset a dataset?

The really, really quick way is:

    * QOG example.
    use data/qog2011 if !mi(wdi_fr, wdi_gdpc, undp_gini), clear
    * GSS example.
    use data/gss2010 if year==2006 & !mi(age, sex, educ, partyid)
    * ESS example.
    use data/ess2008 if !mi(agea, gndr, happy)

But this means that you won't be able to analyze missing values with `misstable`, so avoid that for now.

## Why and how to recode country-level continuous variables?

Here's a minimal example, with poverty levels and quartiles of GDP per capita.

    * Load the data.
    use data/qog2011, clear
    * Create quartiles of GDP per capita.
    xtile gdpc_q4 = wdi_gdpc, nq(4)
    * Summarize poverty in each quartile.
    tab gdpc_q4, sum(wdi_pbpl)
    * Bar plot of mean poverty level by quartile of GDP per capita.
    gr bar wdi_pbpl, over(gdpc_q4) yti("% below poverty line")

The interpretation is straightforward. The last quartile is unrepresentative (very low N). More complex example:
 
    * Use UN geographic areas (requires that you -ssc install kountry- first.)
    kountry ccodealp, from(iso3c) geo(un)
    * Log GDP per capita.
    gen log_gdpc = ln(wdi_gdpc)
    * Label variable.
    la var log_gdpc "GDP per capita (log-constant USD)"
    * Scatterplot.
    sc wdi_pbpl log_gdpc, mlab(ccodealp) m(i) by(GEO)

This is a more complex treatment. The scatterplot will be studied at a later stage, when we study correlation.

## What is, once and for all, the real best way to recode a continuous variable?

Here's a minimal example, with age groups. In surveys, there is generally a conventional way to define groups.

    * Load example data.
    use data/nhis2009
    * Recode age to groups.
    gen xgroups = irecode(x, 25, 45, 65, .)
    
This is the safest way. It cuts the data to four groups: [min, 25], [26, 45] and [65, max]. See Week 3.

## Could you show a way to choose one year from the General Social Survey?

Here's a minimal example, with a short list of variables (socio-demographics, education and gun ownership).
    
    * Load example data.
    use data/gss2010, clear
    * Create a variable equal to 0 if there is no missing data in the list.
    gen missing = mi(age, sex, educ, shotgun)
    * Tabulate the variable by survey year.
    tab year missing, row nof

In this example, the best choices are 2002 and 2004, which still miss 30% and therefore are not representative.

## Is a skewness of ... alright? Is a kurtosis of ... alright?

Look at a histogram with an overlaid normal distribution and see for yourself. See Stata Guide, Section 9.

## Do we have to delete all observations with missing data, or can we keep some with missing values?

Technically, you could keep observations with missing values, but your final model will eventually ignore them.

(Subsetting to 'full data observations' is called listwise deletion. Regression modelling requires it.)

## Is a number of countries of ... alright with Quality of Government data?

* Anything too low will critically affect world representativeness. Check the example below.
* Statistically, N < 30 is problematic in most situations. My conservative benchmark is N = 50.

Here's a minimal example, with a short list of variables. It uses geographic regions to assess representativeness.

    * Load the data.
    use data/qog2011, clear
    * Create a variable equal to 0 if there is no missing data in the list.
    gen missing = mi(wdi_gdpc, wdi_pbpl, gol_polreg, ti_cpi)
    * Tabulate the variable with geographic regions.
    tab ht_region missing
    * Tabulate only row percentages.
    tab ht_region missing, row nof

In this example, N = 86 and you will lose regional representativeness, which might or not fit your project.

## What do you expect from a comparison between countries with survey data?

* I expect a substantive rationale for the comparison.
* I also expect a minimal analysis of each population.

Here's a minimal example, with Germany and Turkey. I use survey weights in the final estimation command.

    * Load example data.
    use data/ess2008, clear
    * Subset to respondents in Germany and Turkey.
    keep if inlist(cntry, "DE", "TR")
    * Create age groups.
    gen age4:age4 = irecode(agea, 25, 45, 65, .)
    * Label groups.
    la de age4 0 "15-25" 1 "26-45" 2 "46-65" 3 "66+"
    * Inspect (weighted) socio-demographics.
    bys cntry: fre age4 [aw=dweight]

Turkey has roughly twice more youth, a younger labour force and three times less pensioners than Germany.

## Why can't we recode a binary variable to a logged one?

Because variable transformations apply only to variables that can be made more normally distributed---continuous ones.

(Binary variables answer to different distributions, i.e. the binomial ones and the Poisson one for count data.)

## (Do you realize how hard this is, and) how exactly are we graded?

This is hard work, because you need both social science and statistics to get it right.

* I grade the overall quality and completeness of the first draft from 1 to 5, or 0 if past deadline.
* I grade the revised draft on similar criteria, also taking your response to feedback into account.
* I grade the final paper from 1 to 10, or 0 if past deadline. I sum all grades for a mark out of 20.

Grades should be the least of your concerns. Very few groups fail this course. Study, drink plenty of fluids :)

## How can we make it fun?

Smileys or ASCII art in your code usually does the trick, along with a good playlist.

Hope this helps!

Best wishes,

François

P.S. Remember to email with the "SRQM:" prefix in your subject. _Not_ "SQRM". Picture related.

![SRQM ≠ SQRM](http://i.imgur.com/J9Yc8DH.png)