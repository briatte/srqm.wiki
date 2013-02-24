| #  | Session, slides      | Data    | Essential commands                                           | Textbook readings    |
|:---|:---------------------|---------|:-------------------------------------------------------------|:---------------------|
| 1  | **Introduction**     |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | F & T, ch. 1         |
|    | The topic            |         | File navigation:      `browse`, `doedit`                     | Urdan, ch. 1 |
|    | The course           |         | Command execution:    `do`, `run`, `log`                     | |
|    | Notes                |         | Command installation: `adopath`, `ssc install`, `srqm`       | |
| 2  | **Datasets**         | NHIS    | Data load:            `use`, `clear`, `svyset`               | [Data `README` file][data] |
|    | Data sources         |         | Data description:     `lookfor` `d`, `codebook`              | Dataset documentation |
|    | Data structure       |         | Missing values:       `count`, `li`, `in`, `misstable`       | |
|    | Data exploration     |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           | |
| 3  | **Variables**        | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | F & T, ch. 2.1–2.4   |
|    | Definitions          |         | Tabulating:           `tab, gen()`, `tab, sum()`, `table`    | Urdan, ch. 2-3       |
|    | Issues               |         | Recoding:             `gen`, `clonevar`, `ren`, `replace`    | |
|    | Recoding             |         | Encoding:      `la`, `recode`, `irecode`, `decode`, `encode` | |
| 4  | **Distributions**    | NHIS    | Density:              `hist`, `kdensity`, `gr hbox`          | F & T, ch. 2.5–2.6   |
|    | Histograms           |         | Normality:            `symplot`, `pnorm`, `qnorm`            | Urdan, ch. 4-5       |
|    | Descriptors          |         | Transformations:      `gladder`                              | |
|    | Normal distribution  |         | Confidence intervals: `ci`, `prop`, `serrbar`                | |
| 5  | **First draft**      | NHIS    |                                                              | F & T, ch. 5         |
|    |                      |         | Review of essential commands                                 | Urdan, ch. 6-7       |
|    |                      |         | Summary statistics tables: `stab`                            | |
|    |                      |         |                                                              | |
| 6  | **Comparison**       | ESS     |                                                              | F & T, ch. 6-7       |
|    |  Estimation          |         | Comparing means:    `ttest`, `prtest`, `gr dot`, `gr bar`    | Urdan, ch. 9 and 14  |
|    |  Significance        |         | Proportions:        `chi2`, `tabchi`, `V`, `spineplot`       | |
|    |  Tests               |         |                                                              | |
| 7  |  **Correlation**     |         |                                                              | F & T, ch. 6-7       |
|    |                      |         | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        | Urdan, ch. 9 and 14  |
|    |                      |         | Correlation matrixes:      `sc`, `gr mat`                    | |
|    |                      |         |                                                              | |
| 8  | **Regression**       | QOG     |                                                              | F & T, ch. 4         |
|    |                      |         | Least squares:      `reg`, `i.`, `predict`, `rvfplot`        | Urdan ch. 13         |
|    |                      |         | Visualization:      `lfit`, `lfitci`, `lowess`               | |
|    |                      |         |                                                              | |
| 9  | **Revised draft**    | QOG     |                                                              | F & T, ch. 8.1-8.2, 10.1 |
|    |                      |         | Review of essential commands                                 | |
|    |                      |         | Model interpretation:      `leanout`, `estout`               | |
|    |                      |         |                                                              | |
| 10 | **Linear regression**| ESS     |                                                              | F & T, ch. 9.1-9.2, 11 |
|    |                      |         | Residuals:                 `rsta`, `rvpplot`, `avplot`       | |
|    |                      |         | Specification:             `b`, `vif`, `c.`, `#`             | |
|    |                      |         |                                                              | |
| 11 | **Logistic regression** | ESS  |                                                              | F & T, ch. 12.1-12.3, 13.1-13.3 |
|    |                      |         | Odds ratios:           `tabodds`                             | |
|    |                      |         | Specification:         `logit`, `ologit`, `linktest`         | |
|    |                      |         |                                                              | |
| 12 | **Final paper**      | GSS     |                                                              | Everything not read so far |
|    |                      |         | Marginal effects: `margins`, `marginsplot`                   | |
|    |                      |         | Panel effects: `xtset`,  `xtreg`, `xtlogit`, `re`, `fe`      | |
|    |                      |         |                                                              | |

[data]: https://github.com/briatte/srqm/blob/master/data/README.md

## Notes

* the final deadline is usually one week after the last class.
* the `repl` command is in the works and might be added later.
