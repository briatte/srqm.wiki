| #   | Topics                          | Data    | Essential commands                                          |
|:----|:--------------------------------|---------|:------------------------------------------------------------|
| 1   | **Stata**                       |         | Folder navigation:    `cd`, `ls`, `mkdir`                   |
|     |                                 |         | File navigation:      `browse`, `doedit`                    |
|     |                                 |         | Command execution:    `do`, `run`, `log`                    |
|     |                                 |         | Command installation: `adopath`, `ssc install`              |
|     |                                 |         |                                                             |
| 2   | **Datasets**                    | NHIS    | Data load:            `use`, `clear`, `svyset`              |
|     |                                 |         | Data description:     `d`, `codebook`, `ren`                |
|     |                                 |         | Sample subsetting:    `count`, `if`, `in`                   |
|     |                                 |         | Data subsetting:      `keep`, `drop`, `mi()`                |
|     |                                 |         |                                                             |
| 3   | **Variables**                   | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`  |
|     |                                 |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`  |
|     |                                 |         | Recoding:             `replace`, `recode`, `irecode`        |
|     |                                 |         | Encoding:             `la`, `decode`, `encode`              |
|     |                                 |         |                                                             |
| 4   | **Distributions**               | NHIS    | Visualization:        `hist`, `kdensity`, `gladder`         |
|     |                                 |         | Normality:            `symplot`, `pnorm`, `qnorm`           |
|     |                                 |         |                                                             |
| 5a  | **Estimation**                  | NHIS    | Confidence intervals: `ci`                                  |
|     |                                 |         | Interactions:         `gr box`, `gr dot`, `spineplot`, `sc` |
|     |                                 |         | Summary statistics:   `stab`, `outreg2`                     |
|     | *+ 5b*                          | QOG-SOC | Additional examples with country-level data. |
|     |                                 |         |                                                             |
| 6   | **Association**                 | ESS     | Comparison of means:  `ttest`, `prtest`                     |
|     |                                 |         | Comparison of proportions: `tab, chi2`, `tabchi`, `tabodds` |
|     |                                 |         |                                                             |
| 7   | **Correlation**                 | QOG     | Correlation matrix:   `corr`, `pwcorr`, `mkcorr`            |
|     |                                 |         | Visualization:        `sc`, `gr mat`                        |
|     |                                 |         |                                                             |
| 8   | **Simple regression (I)**       | QOG     | Linear regression:    `reg`, `predict`                      |
|     |                                 |         | Logistic regression:  `logit`                               |
|     |                                 |         |                                                             |
| 9a  | **Simple regression (II)**      | NHIS    | Regression dummies:    `i.`                                 |
|     |                                 |         | Replication material:  `repl`, `outreg2`                    |
|     | *+ 9b*                          | EBM     | Additional examples with categorical outcomes. |
|     |                                 |         |                                                             |
| 10  | **Multiple regression (I)**     | GSS     | Marginal effects:     `#`, `margins`, `marginsplot`         |
|     |                                 |         |                                                             |
| 11a | **Multiple regression (II)**    | QOG-SOC | Diagnostics:          `rvfplot`, `rvpplot`, `vif`           |
|     |                                 |         | Model estimation:     `estout`, `leanout`                   |
|     | *+ 11b*                         | ESS     | Additional examples with marginal effects. |
|     |                                 |         |                                                             |
| 12  | **Extensions**                  |         | Panel clustering:     `vce(cluster)`, `xtset`               |
|     |                                 |         | Time series detrending: `line`, `tsset`, `corrgram`         |
|     |                                 |         | Bootstrap simulation: `bootstrap`, `clarify`                |
|     |                                 |         |                                                             |
