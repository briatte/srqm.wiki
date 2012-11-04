The numbers refer to the course do-files from the [Replication](https://github.com/briatte/srqm/tree/master/Replication) folder.

| #   | Topics                  | Data    | Essential commands                                          |
|:----|:------------------------|---------|:------------------------------------------------------------|
| 1   | **Stata**               |         | Folder navigation:    `cd`, `ls`, `mkdir`                   |
|     |                         |         | File navigation:      `browse`, `doedit`                    |
|     |                         |         | Command execution:    `do`, `run`, `log`                    |
|     |                         |         | Command installation: `adopath`, `ssc install`              |
| 2   | **Datasets**            | NHIS    | Data load:            `use`, `clear`, `svyset`              |
|     |                         |         | Data description:     `d`, `codebook`, `ren`                |
|     |                         |         | Sample subsetting:    `count`, `if`, `in`                   |
|     |                         |         | Data subsetting:      `keep`, `drop`, `mi()`                |
| 3   | **Variables**           | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`  |
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`  |
|     |                         |         | Recoding:             `replace`, `recode`, `irecode`        |
|     |                         |         | Encoding:             `la`, `decode`, `encode`              |
| 4   | **Distributions**       | NHIS    | Visualization:        `hist`, `kdensity`, `gladder`         |
|     |                         |         | Normality:            `symplot`, `pnorm`, `qnorm`           |
| 5a  | **Estimation**          | NHIS    | Confidence intervals: `ci`                                  |
|     |                         |         | Interactions:         `gr box`, `gr dot`, `spineplot`, `sc` |
|     |                         |         | Summary statistics:   `[[stab]]`, `outreg2`                     |
| 5b  |                         | QOG-SOC | Additional examples with country-level data. |
| 6   | **Association**         | ESS     | Comparison of means:  `ttest`, `prtest`                     |
|     |                         |         | Comparison of proportions: `tab, chi2`, `tabchi`, `tabodds` |
| 7   | **Correlation**         | QOG     | Correlation matrix:   `corr`, `pwcorr`, `mkcorr`            |
|     |                         |         | Visualization:        `sc`, `gr mat`                        |
| 8   | **Simple regression**   | QOG     | Linear regression:    `reg`, `predict`                      |
|     |                         |         | Logistic regression:  `logit`                               |
| 9a  |                         | NHIS    | Regression dummies:    `i.`                                 |
|     |                         |         | Replication material:  `[[repl]]`, `outreg2`                    |
| 9b  |                         | EBM     | Additional examples with categorical outcomes.              |
| 10  | **Multiple regression** | GSS     | Marginal effects:     `#`, `margins`, `marginsplot`         |
|     |                         |         | Standardized coefficients: `beta`              |
| 11a |                         | QOG-SOC | Diagnostics:          `rvfplot`, `rvpplot`, `vif`           |
|     |                         |         | Model estimation:     `estout`, `leanout`                   |
| 11b |                         | ESS     | Additional examples with marginal effects. |
| 12  | **Extensions**          |         | Panel clustering:     `vce(cluster)`, `xtset`               |
|     |                         |         | Time series detrending: `line`, `tsset`, `corrgram`         |
|     |                         |         | Bootstrap simulation: `bootstrap`, `clarify`                |

## Selected essential commands

1. [intro] `cd` `use` `clear`
2. `lookfor`, `d`, `svyset`, `count`, `if`, `drop`
3. `fre`, `su`, `tab`, `recode`, `replace`
4. `hist`, `symplot`, `pnorm`, `gladder`, `ln`
5. [review]; `spineplot`, `ci`, `outreg2`
6. `ttest`, `prtest`, `chi2 V`, `tabchi`, `tabodds`
7. `sc`, `corr`, `gr mat`, `mkcorr`
8. `reg`, `logit`, `predict`, `rvfplot`
9. [review]; `i.`, `c.`, `#`, `outreg2`
10. `beta`, `margins`, `marginsplot`
11. [review]; `vif`, `rvpplot`
12. `bootstrap`, `cluster`, `D.`

## Quibbles

- the package update loops fail to see `tab_chi` (the command is `tabchi`).
- `week8`: the `ren` group command fails on Stata < 12.