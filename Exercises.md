There are exercises at the end of the weekly slides. Here are some more.

## Session 2

Load the European Social Survey 2008 dataset and find all variables on discrimination.

    use data/ess2008, clear
    lookfor discrim

How many countries are there in the dataset?

    lookfor country
    codebook cntry

Load the Quality of Government 2011 dataset and find all variables on corruption. Which one has the most observations?

    use data/qog2011, clear
    lookfor corrupt
    codebook gir_acrl hf_corrupt iag_rltc irai_tac ti_* wbgi_*, c

Variable `wbgi_cce` seems like a good candidate.

## Session 2 (extras)

Find the variables holding country names, World Bank country codes and GDP. For how many countries is there no available measure? Which countries are these?

    use datasets/qog2011, clear
    lookfor country gdp
    count if mi(wdi_gdp)
    li cname if mi(wdi_gdp)

The U.S. Navy spends around $2bn/year on fuel; how many countries have a GDP smaller than the U.S. Navy fuel consumption?

    use datasets/qog2011, clear
    li cname if wdi_gdp/10^9 < 2`

## Session 3

Load the European Social Survey 2008 dataset and find the variable measuring left/right political positioning. How continuous is the measurement?

    use data/ess2008, clear
    lookfor left
    fre lrscale
￼￼￼
Load the Quality of Government 2011 dataset and find all variables on democracy. Which measure seems most reliable?

    use data/qog2011, clear
    lookfor democ regime
    codebook ht_regtype gol_polreg, c

I would personally go for a logical (i.e. binary) rather than continuous measure.

## Session 4

Both exercises use the Quality of Government dataset.

    use datasets/qog2011, clear

What countries have much more females in government?

    lookfor female
    gr box gid_fgm, mark(1, mlab(ccodealp))

How is the female-to-male income ratio distributed?

    hist gid_rfmi, normal
    su gid_rfmi, d

It's rather normally distributed, with a slight negative skew (-.3). The mean and the median are less than two percentage points apart. However…

    gladder gid_fgm
    gen sqrt_gid_fgm = sqrt(gid_fgm)
    su sqrt_gid_fgm, d

… there is a possible improvement by (square) rooting the variable. Stata can compute this on its own, which I do not recommend using, but there is the command:

    ladder gid_fgm, gen(gid_fgm2)

Same question with confidence variables.

    d wvs_e069*
    tabstat wvs_e069*, s(skew kurt) c(s)

Confidence in churches and the United Nations are good candidates for approximations of the normal distribution.

Plot the Gini coefficient over quartiles of GDP per capita:

    xtile gdpc4 = wdi_gdpc, nq(4)
    tab gdpc4, sum(wdi_gdpc) // check
    gr box undp_gini, over(gdpc4) mark(1, mlab(ccodealp))

Note that there is a variable with slightly more observations for the Gini coefficient, but read the codebook: it is less accurately measured and some measures go back longer in time.

## Session 8

Do majoritarian electoral regimes (`gol_est2`) lead to significantly more or less political parties (`gol_enep`)?

    use datasets/qog2011, clear
    tab gol_est2, summ(gol_enep)
    tab gol_est2, gen(esys_)
    ttest gol_enep, by(esys_1)