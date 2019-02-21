The following teaching datasets are included in this repository, in zipped Stata [`.dta`](https://www.stata.com/help.cgi?dta) format:

| Filename       | Dataset                                 | Year(s)                         |
|:---------------|:----------------------------------------|:--------------------------------|
| `ess0816`      | [European Social Survey][ess] (ESS)     | Rounds 4, 2008-9, and 8, 2016-7 |
| `gss7616`      | [U.S. General Social Survey][gss] (GSS) | 1976, 1986, 1996, 2006 and 2016 |
| `nhis1017`     | [U.S. National Health Interview Survey][nhis] (NHIS) | 2010 and 2017      |
| `qog2019`      | [Quality of Government][qog] (QOG)      | 2015 ± approx. 3 years          |
| `wvs9904`      | [World Values Survey][wvs] (WVS)        | Wave 4, 1999-2004               |

[ess]: http://www.europeansocialsurvey.org/
[gss]: http://www3.norc.org/GSS+Website/
[nhis]: http://www.cdc.gov/nchs/nhis.htm
[qog]: http://www.qog.pol.gu.se/data/datadownloads/qogstandarddata/
[wvs]: http://www.worldvaluessurvey.org/

The QOG dataset compiles variables from several high-quality country-level datasets; all other datasets are single-country or cross-country individual-level surveys.

All datasets are used in class _and_ for student research projects, except for the NHIS dataset, which is "for class only".

# Important notes

- The zipped versions of the datasets available in this repository are those used in class. They are __teaching versions__ that contain only a selection of the original variables. Please do not redistribute the datasets, and do not use them for any other purpose than instruction.

- Please also make sure to __cite the datasets__ appropriately. Citation templates can be found in the __technical documentation__ of the datasets, as well as in the `_readme.txt` files present in the `data` folder, which contain more detailed information on each dataset.

## Compatibility

All datasets are provided in [`.dta-format 115`](https://www.stata.com/help13.cgi?dtaversion) and should therefore be readable with Stata 12+. The plan is to make them available in Stata 8/9+ format soon.

Some datasets might contain more than 2,047 variables, which might be an issue with older versions of Stata.

## Former datasets (pre-0.7.x)

| Filename       | Dataset                               | Year(s)                  |
|:---------------|:--------------------------------------|:-------------------------|
| `ess0810`      | [European Social Survey][ess] (ESS)   | Rounds 4-5, c. 2008-9 and 2010-11 |
| `gss0014`      | [General Social Survey][gss] (GSS)    | 2000-2014                |
| `nhis9711`     | [National Health Interview Survey][nhis] (NHIS) |    1997-2011   |
| `qog2016`      | [Quality of Government][qog] (QOG)    | 2012 ± approx. 3 years   |
| `wvs2000`      | [World Values Survey][wvs] (WVS)      | Wave 4, 1999-2004        |

# Additional data sources

My [Quantitative Social Science Data](https://f.briatte.org/teaching/quanti/data/) page has links to other sources that you might find useful.