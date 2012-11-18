The numbers refer to the course do-files from the [Replication](https://github.com/briatte/srqm/tree/master/Replication) folder.

| #   | Topics                  | Data    | Essential commands                                           | Slides                                       |
|:----|:------------------------|---------|:-------------------------------------------------------------|----------------------------------------------|
| 1   | **Stata**               |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | **Introduction**                             |
|     |                         |         | File navigation:      `browse`, `do edit`                    |        |
|     |                         |         | Command execution:    `do`, `run`, `log`                     |        |
|     |                         |         | Command installation: `adopath`, `ssc install`               |        |
| 2   | **Datasets**            | NHIS    | Data load:            `use`, `clear`, `svyset`               |        |
|     |                         |         | Data description:     `lookfor` `d`, `codebook`, `ren`       |        |
|     |                         |         | Missing values:       `count`, `li`, `in`, `misstable`       |        |
|     |                         |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           |        |
| 3   | **Variables**           | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   |        |
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   |        |
|     |                         |         | Recoding:             `gen`, `replace`, `recode`, `irecode`  |        |
|     |                         |         | Encoding:             `la`, `decode`, `encode`               |        |
| 4   | **Distributions**       | NHIS    | Density:              `hist`, `kdensity`                     |        |
|     |                         |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` |        |
|     |                         |         | Confidence intervals: `ci`, `serrbar`                        |        |
|     |                         |         | Proportions:          `prop`, `gr bar`, `spineplot`          |        |
| 5   | **First draft**         | NHIS    | Summary statistics:   `[[stab]]`                             | **Instructions** |
|     |                         |         | Project replication:  `[[repl]]`                             |        |
| 6   | **Comparison**          | ESS     | Comparing means:        `test`, `protest`                    | old    |
|     |                         |         | Proportions:          `tab, chi2`, `tabchi`, `spineplot`     |        |
| 7   | **Correlation**         | QOG     | Correlation coefficients:   `corr`, `pwcorr`, `mkcorr`       | new    |
|     |                         |         | Correlation matrixes:       `sc`, `gr mat`                   |        |
| 8   | **Regression**          | QOG     | Simple regression:          `reg`, `predict`                 | new    |
|     |                         |         | Visualization:              `lfit`, `lfitci`, `rvfplot`      |        |
| 9   | **Second draft**        | ESS     | Model interpretation: `leanout`                              | **Instructions** |
|     |                         |         | Model export:         `estout`                               |        |
| 10  | **Linear regression**   | GSS     | Multiple regression:  `r`, `beta`, `rvpplot`, `vif`          | old    |
|     |                         |         | Regression dummies:   `i.`                                   |        |
| 11  | **Logistic regression** | ESS     | Odds ratios, logit:   `tabodds`, `logit`                     | old    |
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