`burd` makes the [ColorBrewer](http://colorbrewer2.org/) `RdBu` diverging color scheme available in Stata. My personal preference is to start with blue rather with red (as Stata does in the default `s2color` scheme), so the scheme has been inverted and is therefore called `BuRd`.

Here's a scatterplot with `burd` (set as default on my system). The dashed style for `yline` and `xline` is passed by default.

![Imgur](http://i.imgur.com/GjM3H.png)

    sc wdi_fr bl_asyt25, yline(ybar) xline(xbar)

The `scheme-burd` file contains the essential scheme settings. It draws on [Edwin Leuven's](http://leuven.economists.nl/stata.php) `bw` and `set1` schemes, which in turn draw on ColorBrewer and on the `lean` scheme by [Svend Juul](http://www.sscnet.ucla.edu/soc/faculty/mason/readings/juul_sj_2003.pdf). The scatterplot matrix below shows how much has been borrowed from other schemes: this is the same result than you would get with Leuvens' `bw` or Juul's `lean1`.

![Imgur](http://i.imgur.com/wuq6Q.png)

    gr mat `vars' name(grmat, replace)

The qualitative colors in `scheme-burd` follow the order of `s2color` and use the color values from the 7-class diverging color schemes available in ColorBrewer. The scheme falls back on `s2color` after the ninth data class. Colors are shown at 75% intensity and were *not* tested for color blindness; sorry. Below is a comparison of `burd` and `s2color`.

![Imgur](http://i.imgur.com/0XTHD.png) ![Imgur](http://i.imgur.com/sSjax.png)

    use datasets/qog2011, clear // Quality of Government data
    gr bar wdi_fr, over(ht_region) asyvars legend(pos(1) row(1) ///
        order(1 "1" 2 "2" 3 "3" 4 "4" 5 "5" 6 "6" 7 "7" 8 "8" 9 "9" 10 "10")) ///
        yti("") scheme(burd)

The `scheme-burd3` to `scheme-burd11` files implement diverging blue-red colors for up to 11 data classes. The main point of the scheme is to make gradients in mosaic plots or bar plots with ordinal data. The blue-red gradients in `burd` support 3 to 11 data classes: just choose the appropriate scale with the `scheme(burd#)` option, where `#` is the number of data classes to make the scheme diverge over.

Here's a first example with a `spineplot` schemed by `burd5`:

![Imgur](http://i.imgur.com/KeaEx.png)

    spineplot health raceb, scheme(burd5)

Here's another example that shows in a course session, and where `burd5` gives you more or less the same nice gradient effect that you can see in some Eurobarometer documentation (the data here is a different source):

![Imgur](http://i.imgur.com/Y9yF5.png)

    use datasets/ess2008, clear
    tab trrtort, gen(torture_)
    gr hbar torture_* [aw=dweight], stack over(cntry, sort(1)des lab(labsize(*.8))) ///
        yti("Torture is never justified even to prevent terrorism") ///
        legend(rows(1) order(1 "Strongly agree" 2 "" 3 "Neither" 4 "" 5 "Strongly disagree")) ///
        scheme(burd5)

And here's a more laborious example showing fertility rates by education at the country level, with countries shown as World Bank country codes and colored by blue-red quartiles with `burd4`:

![Imgur](http://i.imgur.com/PLXO6.png)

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

There are lots of possible tweaks, and also certainly some overkills:

![Imgur](http://i.imgur.com/SeB1b.png)

I like it for the moment, hope you'll also enjoy it. Students have not complained about losing `s2color` for `burd`.