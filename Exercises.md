There are exercises at the end of the weekly slides. Here are some more.

## Session 2

Find the variables holding country names, World Bank country codes and GDP. For how many countries is there no available measure? Which countries are these?

    use datasets/qog2011, clear
    lookfor country gdp
    count if mi(wdi_gdp)
    li cname if mi(wdi_gdp)

The U.S. Navy spends around $2bn/year on fuel; how many countries have a GDP smaller than the U.S. Navy fuel consumption?

    use datasets/qog2011, clear
    li cname if wdi_gdp/10^9 < 2`

## Session 8

Do majoritarian electoral regimes (`gol_est2`) lead to significantly more or less political parties (`gol_enep`)?

    use datasets/qog2011, clear
    tab gol_est2, summ(gol_enep)
    tab gol_est2, gen(esys_)
    ttest gol_enep, by(esys_1)

