`BuRd` is a custom graph scheme to Stata. It scheme is documented on [its own wiki](https://github.com/briatte/burd/wiki) and can be downloaded separately from the course from SSC or [through GitHub](https://github.com/briatte/burd). The course setup installs it with the following command:

    ssc install scheme-burd, replace

The plot below shows an example of its use with a course dataset.

    use datasets/ess2008, clear // European Social Survey data
    tab trrtort, gen(torture_)
    gr hbar torture_* [aw=dweight], stack over(cntry, sort(1)des lab(labsize(*.8))) ///
        yti("Torture is never justified even to prevent terrorism") ///
        legend(rows(1) order(1 "Strongly agree" 2 "" 3 "Neither" 4 "" 5 "Strongly disagree")) ///
        scheme(burd5)

![Imgur](http://i.imgur.com/Y9yF5.png)
