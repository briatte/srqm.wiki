## Description 

The `burd` Stata graph scheme is a reverse implementation of Cynthia Brewer's [ColorBrewer](http://colorbrewer2.org/) `RdBu` diverging color scheme. The files are in the [`setup` folder](https://github.com/briatte/srqm/tree/master/setup). A [blog post](http://srqm.tumblr.com/post/44632966728/plotting-with-burd) adds detail to the presentation below.

The scheme is similar to the `BuRd` scheme that appears in [Maurizio Pisati's](http://www.stata.com/meeting/italy12/abstracts/materials/it12_pisati.pdf) `spmap` command for spatial data. Its default settings further draw on [Edwin Leuven's](http://leuven.economists.nl/stata.php) schemes, which in turn draw on [Svend Juul's](http://www.sscnet.ucla.edu/soc/faculty/mason/readings/juul_sj_2003.pdf) `lean` schemes.

The qualitative colors roughly match those of `s2color` with those from the 7-class diverging schemes from ColorBrewer, and the scheme falls back on `s2color` after the ninth data class. Bar colors are shown at 75% intensity. These settings have *not* been tested yet for color blindness.

The `scheme-burd3` to `scheme-burd11` files implement diverging blue-red colors for up to 11 data classes. The appropriate scale should be passed with the `scheme(burd#)` option, where `#` is the number of diverging data classes.

## Examples

    use datasets/nhis2009, clear // National Health Interview Survey data
    spineplot health raceb, scheme(burd5)

![Imgur](http://i.imgur.com/KeaEx.png)

    use datasets/ess2008, clear // European Social Survey data
    tab trrtort, gen(torture_)
    gr hbar torture_* [aw=dweight], stack over(cntry, sort(1)des lab(labsize(*.8))) ///
        yti("Torture is never justified even to prevent terrorism") ///
        legend(rows(1) order(1 "Strongly agree" 2 "" 3 "Neither" 4 "" 5 "Strongly disagree")) ///
        scheme(burd5)

![Imgur](http://i.imgur.com/Y9yF5.png)

    use datasets/qog2011, clear // Quality of Government data
    cap gen y = wdi_fr
    cap gen x = bl_asyt25
    cap drop q
    xtile q = births, nq(4)
    local mark "ms(i) mlab(ccodewb) mlabp(0)"
    local plot "sc y x if q==1, scheme(burd4) `mark'"
    forval i = 2/4 {
        local plot = "`plot' || sc y x if q==`i', `mark'"
    }
    tw `plot'

![Imgur](http://i.imgur.com/PLXO6.png)

## Matrixes

![Imgur](http://i.imgur.com/wIlqB.png)

![Imgur](http://i.imgur.com/26kEs.png)

## Comparisons

![Imgur](http://i.imgur.com/nKAVX.png)

![Imgur](http://i.imgur.com/Fiq2u.png)

![Imgur](http://i.imgur.com/KJTsh.png)