The numbers refer to the course do-files from the [Replication](https://github.com/briatte/srqm/tree/master/Replication) folder.

| #   | Topics                  | Data    | Essential commands                                          |
|:----|:------------------------|---------|:------------------------------------------------------------|
| 1   | **Stata**               |         | Folder navigation:    `cd`, `ls`, `mkdir`                    |
|     |                         |         | File navigation:      `browse`, `do edit`                    |
|     |                         |         | Command execution:    `do`, `run`, `log`                     |
|     |                         |         | Command installation: `adopath`, `ssc install`               |
| 2   | **Datasets**            | NHIS    | Data load:            `use`, `clear`, `svyset`               |
|     |                         |         | Data description:     `d`, `codebook`, `ren`                 |
|     |                         |         | Sample subsetting:    `count`, `if`, `in`, `misstable`       |
|     |                         |         | Data subsetting:      `keep`, `drop`, `mi()`                 |
| 3   | **Variables**           | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   |
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   |
|     |                         |         | Recoding:             `replace`, `recode`, `irecode`         |
|     |                         |         | Encoding:             `la`, `decode`, `encode`               |
| 4   | **Distributions**       | NHIS    | Density:              `hist`, `kdensity`                     |
|     |                         |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` |
|     |                         |         | Confidence intervals: `ci`, `serrbar`                        |
|     |                         |         | Proportions:          `prop`, `gr bar`, `spineplot`          | 
| 5   | **First draft**         | NHIS    | Summary statistics:   `[[stab]]`                             |
|     |                         |         | Project replication:  `[[repl]]`                             |
| 6   | **Association**         | ESS     | Comparing means:        `test`, `prtest`                     |
|     |                         |         | Comparing proportions:  `tab, chi2`, `tabchi`, `spineplot`   |
| 7   | **Correlation**         | QOG     | Correlation coefficients:   `corr`, `pwcorr`, `mkcorr`       |
|     |                         |         | Correlation matrixes:       `sc`, `gr mat`                   |
| 8   | **Simple regression**   | QOG     | Linear regression:          `reg`, `predict`                 |
|     |                         |         | Visualization:              `lfit`, `lfitci`, `rvfplot`      |
| 9   | **Multiple regression** | GSS     | Standardized coefficients:  `beta`                           |
|     |                         |         | Regression dummies:         `i.`                             |
| 10  | **Second draft**        | ESS     | Model interpretation: `leanout`                              |
|     |                         |         | Model export:         `estout`                               |
| 11  | **Extensions**          | QOG     | Diagnostics:          `rvpplot`, `vif`                       |
|     |                         |         | Margins:              `#`, `margins`, `marginsplot`          |
| 12  | **Final draft**         | ESS     | Logistic regression:  `logit`                                |
|     |                         |         | Bootstrap simulation: `bootstrap`, `clarify`                 |

## Selected essential commands

1. [intro] `cd` `use` `clear`
2. `look for`, `d`, `svyset`, `count`, `if`, `drop`
3. `fre`, `su`, `tab`, `recode`, `replace`
4. `hist`, `symplot`, `pnorm`, `gladder`, `ln`
5. [review]; `stab`, `repl`
6. `ttest`, `prtest`, `chi2 V`, `tabchi`, `tabodds`
7. `sc`, `corr`, `gr mat`, `mkcorr`
8. `reg`, `predict`, `rvfplot`
9. `beta`, `i.`
10. [review]; `estout`, `leanout`
11. `rvpplot`, `vif`, `#`, `margins`, `marginsplot`
12. `bootstrap`, `clarify`

## Quibbles

- the package update loops fail to see `tab_chi` (the command is `tab chi`).
- `week8`: the `ren` group command fails on Stata < 12.