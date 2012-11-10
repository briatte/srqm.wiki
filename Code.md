The numbers refer to the course do-files from the [Replication](https://github.com/briatte/srqm/tree/master/Replication) folder.

| #   | Topics                  | Data    | Essential commands                                           | Slides |
|:----|:------------------------|---------|:-------------------------------------------------------------|--------|
| 1   | **Stata**               |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | [introduction], folder paths |
|     |                         |         | File navigation:      `browse`, `doedit`                     | datasets and do-files |
|     |                         |         | Command execution:    `do`, `run`, `log`                     | programming essentials |
|     |                         |         | Command installation: `adopath`, `ssc install`               | setup |
| 2   | **Datasets**            | NHIS    | Data load:            `use`, `clear`, `svyset`               | units of analysis, time structure, sampling design |
|     |                         |         | Data description:     `d`, `codebook`, `ren`                 | data structure, codebooks |
|     |                         |         | Sample subsetting:    `count`, `if`, `in`, `misstable`       | missing values, sample size |
|     |                         |         | Data subsetting:      `keep`, `drop`, `mi()`                 |        |
| 3   | **Variables**           | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | continuous variables, central tendency, dispersion |
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   | categorical variables, frequencies |
|     |                         |         | Recoding:             `replace`, `recode`, `irecode`         |        |
|     |                         |         | Encoding:             `la`, `decode`, `encode`               | strings and numbers |
| 4   | **Distributions**       | NHIS    | Density:              `hist`, `kdensity`                     | probability distribution |
|     |                         |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` | Central Limit Theorem |
|     |                         |         | Confidence intervals: `ci`, `serrbar`                        | estimation, standard error |
|     |                         |         | Proportions:          `prop`, `gr bar`, `spineplot`          |        |
| 5   | **First draft**         | NHIS    | Summary statistics:   `[[stab]]`                             | [instructions] |
|     |                         |         | Project replication:  `[[repl]]`                             |        |
| 6   | **Association (1)**     | ESS     | Comparing means:        `ttest`, `prtest`                    | hypothesis tests, t distribution, binomial distribution |
|     |                         |         | Comparing proportions:  `tab, chi2`, `tabchi`, `spineplot`   | conditional probabilities, Chi2 distribution |
| 7   | **Association (2)**     | QOG     | Correlation coefficients:   `corr`, `pwcorr`, `mkcorr`       | [done] review of significance tests; correlation  |
|     |                         |         | Correlation matrixes:       `sc`, `gr mat`                   |        |
| 8   | **Linear regression (1)** | QOG   | Simple regression:          `reg`, `predict`                 | [done] OLS |
|     |                           |       | Visualization:              `lfit`, `lfitci`, `rvfplot`      |        |
| 9   | **Linear regression (2)** | GSS   | Multiple regression:  `r, `beta`, `rvpplot`, `vif`           | old    |
|     |                         |         | Regression dummies:   `i.`                                   |        |
| 10  | **Second draft**        | ESS     | Model interpretation: `leanout`                              | [instructions] |
|     |                         |         | Model export:         `estout`                               |        |
| 11  | **Logistic regression** | ESS     | Logistic regression:  `tabodds`, `logit`                     | old    |
|     |                         |         | Margins:              `#`, `margins`, `marginsplot`          |        |
| 12  | **Final draft**         | QOG     | Panel-corrected errors: `tsset`, `xt`                        | [instructions] |
|     |                         |         | Bootstrap simulation:   `bootstrap`, `clarify`               |        |

## Selected essential commands

1. **Intro.** `cd` `use` `clear`
2. `look for`, `d`, `svyset`, `count`, `if`, `drop`
3. `fre`, `su`, `tab`, `recode`, `replace`
4. `hist`, `symplot`, `pnorm`, `gladder`, `ln`
5. **Review**; in-house commands: `stab`, `repl`
6. `ttest`, `prtest`, `chi2 V`, `tabchi`
7. `sc`, `corr`, `gr mat`, `mkcorr`
8. `reg`, `predict`, `rvfplot`
9. `beta`, `i.`, `rvpplot`, `vif`
10. **Review**; model commands: `estout`, `leanout`
11. `tabodds`, `logit`, `#`, `margins`, `marginsplot`
12. `tsset`, `xt`, `bootstrap`, `clarify`

## Quibbles

- the package update loops fail to see `tab_chi` (the command is `tabchi`).
- `week8`: the `ren` group command fails on Stata < 12.