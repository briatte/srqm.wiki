| #   | Topics                  | Data    | Essential commands                                           | Slides                                       |
|:----|:------------------------|---------|:-------------------------------------------------------------|----------------------------------------------|
| 1   | **Stata**               |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | Introduction                             |
|     |                         |         | File navigation:      `browse`, `do edit`                    |        |
|     |                         |         | Command execution:    `do`, `run`, `log`                     |        |
|     |                         |         | Command installation: `adopath`, `ssc install`               |        |
| 2   | **Datasets**            | NHIS    | Data load:            `use`, `clear`, `svyset`               | Data exploration       |
|     |                         |         | Data description:     `lookfor` `d`, `codebook`, `ren`       |        |
|     |                         |         | Missing values:       `count`, `li`, `in`, `misstable`       |        |
|     |                         |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           |        |
| 3   | **Variables**           | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | Variable exploration       |
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   |        |
|     |                         |         | Recoding:             `gen`, `replace`, `recode`, `irecode`  |        |
|     |                         |         | Encoding:             `la`, `decode`, `encode`               |        |
| 4   | **Distributions**       | NHIS    | Density:              `hist`, `kdensity`                     | Estimation |
|     |                         |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` |        |
|     |                         |         | Confidence intervals: `ci`, `serrbar`                        |        |
|     |                         |         | Proportions:          `prop`, `gr bar`, `spineplot`          |        |
| 5   | **Draft No. 1**         | NHIS    | Summary statistics:   `stab`                             | Review of confidence intervals; project management |
|     |                         |         | Project replication:  `repl`                             |        |
| 6   | **Comparison**          | ESS     | Comparing means:        `test`, `protest`                    | Hypothesis tests |
|     |                         |         | Proportions:          `tab, chi2`, `tabchi`, `spineplot`     |        |
| 7   | **Correlation**         | QOG     | Correlation coefficients:   `corr`, `pwcorr`, `mkcorr`       | Review of significance tests |
|     |                         |         | Correlation matrixes:       `sc`, `gr mat`                   |        |
| 8   | **Draft No. 2**         | QOG     | Simple regression:    `reg`, `predict`, `rvfplot`            | Ordinary Least Squares; visualization of linear fits |
|     |                         |         | Visualization:        `lfit`, `lfitci`, `lowess`             |        |
| 9   | **Regression modeling** | GSS     | Dummies:                    `i.`                             | Review of OLS; standardized coefficients and dummies |
|     |                         |         | Standardized coefficients:  `beta`                           |        |
| 10  | **Linear regression**   | QOG     | Diagnostics:                `rsta`, `vif`, `avplot`          | Diagnostics, partial regression and interactions |
|     |                         |         | Interactions:               `c.`, `#`                        |        |
| 11  | **Logistic regression** | ESS     | Odds ratios, logit:   `tabodds`, `logit`                     | Odds ratios; log-odds; marginal effects |
|     |                         |         | Margins:              `#`, `margins`, `marginsplot`          |        |
| 12  | **Final draft**         | ESS     | Extensions: `bootstrap`, `cluster`, `xt`                     | Bootstrapping; clustering; panel data |
|     |                         |         | Model interpretation: `leanout`, `estout`                    |        |

## Troubleshooting

- Week 6: the package update loop fails to see `tab_chi` (the command is `tabchi`) but still works.
- Weeks 8, 12: the `ren` group command fails on Stata < 12, you'll have to edit the code: `ren `old new` for each variable
- Some of the graphics are probably ugly or hard if you're colourblind. Please let me know.

TODO:

- Week 6, Chi2: remove Cramér's V, focus on Pearson residuals
- add exp() and lowess, remove rvpplot and finalize slides for week8
- improve week10, send to ivo
- get slides for week9 and week10 ready:

  1 INTRO

    I. Data
    
  2 DATA
  3 VARS
  4 DISTR

    II. Assoc.
    
  5 ASSOC 1 (incl. draft 1)
  6 ASSOC 2 (ttest, chi2)
  7 ASSOC 3 (corr)
  
    III. Reg.
    
  8 REG 1 == (1) Example
            (2) OLS
            (3) Output
            (*) Draft 2

  9 REG 2 == (*) review: reg, predict, rvfplot
            (2) how mreg works; lin-log equations
            (3) dummies: i.
            (4) standardised coeffs
            
 10 REG 3 == (1) standardised resid: rsta
            (2) homoscedasticity: vif                 -------- remove robust
            (3) interactions: vif c. #
            (4) avplot

    IV.
 11 LOGIT
 12 PAPER == (1) leanout and estout
             (2) beyond OLS: partial regression, SUREG
             (3) bootstrapping and clustering
             (4) final paper
 
        Thu                         Fri
        10 : 9
        11 : 10, slides 9-10       10 : 8, 9, slides 8
        12 : 12, slides 12         11 : 10, slides 9-10
                                   12 : 12, slides 12

- move readings from F+T to previous session (read in advance)
- week12 slides and final code

- QMM pb set

- week1-7 do-files and slides
- week11  do-file and slides

- ISC
- USHPOL
