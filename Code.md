The numbers refer to the course do-files from the [Replication](https://github.com/briatte/srqm/tree/master/Replication) folder.

| #   | Topics                  | Data    | Essential commands                                           | Slides                                       |
|:----|:------------------------|---------|:-------------------------------------------------------------|----------------------------------------------|
| 1   | **Stata**               |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | **Introduction**                             |
|     |                         |         | File navigation:      `browse`, `do edit`                    | - Datasets and do-files                      |
|     |                         |         | Command execution:    `do`, `run`, `log`                     | - Programming essentials                     |
|     |                         |         | Command installation: `adopath`, `ssc install`               | - Computer setup                             |
| 2   | **Datasets**            | NHIS    | Data load:            `use`, `clear`, `svyset`               | - Units of analysis, time structure, samples |
|     |                         |         | Data description:     `lookfor` `d`, `codebook`, `ren`       | - Data structure and documentation           |
|     |                         |         | Missing values:       `count`, `li`, `in`, `misstable`       | - Missing values, sample size                |
|     |                         |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           | - Logical operators                          |
| 3   | **Variables**           | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | - Central tendency, dispersion               |
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   | - Discrete variables, frequencies            |
|     |                         |         | Recoding:             `gen`, `replace`, `recode`, `irecode`  | - Recodes |
|     |                         |         | Encoding:             `la`, `decode`, `encode`               | - Strings and numbers |
| 4   | **Distributions**       | NHIS    | Density:              `hist`, `kdensity`                     | - Probability distributions |
|     |                         |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` | - Central Limit Theorem |
|     |                         |         | Confidence intervals: `ci`, `serrbar`                        | - Estimation, standard error |
|     |                         |         | Proportions:          `prop`, `gr bar`, `spineplot`          | - Marginal probabilities |
| 5   | **First draft**         | NHIS    | Summary statistics:   `[[stab]]`                             | **Instructions** |
|     |                         |         | Project replication:  `[[repl]]`                             | - Replication material |
| 6   | **Association (1)**     | ESS     | Comparing means:        `test`, `protest`                    | - Hypotheses, *t* and binomial distributions |
|     |                         |         | Proportions:          `tab, chi2`, `tabchi`, `spineplot`     | - Chi-squared distribution |
| 7   | **Association (2)**     | QOG     | Correlation coefficients:   `corr`, `pwcorr`, `mkcorr`       |        |
|     |                         |         | Correlation matrixes:       `sc`, `gr mat`                   |        |
| 8   | **Linear regression (1)** | QOG   | Simple regression:          `reg`, `predict`                 | new |
|     |                           |       | Visualization:              `lfit`, `lfitci`, `rvfplot`      |        |
| 9   | **Linear regression (2)** | GSS   | Multiple regression:  `r, `beta`, `rvpplot`, `vif`           | old    |
|     |                         |         | Regression dummies:   `i.`                                   |        |
| 10  | **Second draft**        | ESS     | Model interpretation: `leanout`                              | **Instructions** |
|     |                         |         | Model export:         `estout`                               |        |
| 11  | **Logistic regression** | ESS     | Logistic regression:  `tabodds`, `logit`                     | old    |
|     |                         |         | Margins:              `#`, `margins`, `marginsplot`          |        |
| 12  | **Final draft**         | QOG     | Panel-corrected errors: `asset`, `xt`                        | **Instructions** |
|     |                         |         | Bootstrap simulation:   `bootstrap`, `clarify`               |        |

## Selected essential commands

1. **Intro.** `cd` `use` `clear`
2. `look for`, `d`, `svyset`, `count`, `if`, `drop`
3. `gen`, `fre`, `su`, `tab`, `recode`, `replace`
4. `hist`, `symplot`, `pnorm`, `gladder`, `ln`
5. **Review**; in-house commands: `stab`, `repl`
6. `ttest`, `prtest`, `chi2 V`, `tabchi`
7. `sc`, `corr`, `gr mat`, `mkcorr`
8. `reg`, `predict`, `rvfplot`
9. `beta`, `i.`, `rvpplot`, `vif`
10. **Review**; model commands: `estout`, `lean out`
11. `tabodds`, `logit`, `#`, `margins`, `marginsplot`
12. `asset`, `xt`, `bootstrap`, `clarify`

## Quibbles

- the package update loops fail to see `tab_chi` (the command is `tab chi`).
- `week8`: the `ren` group command fails on Stata < 12.