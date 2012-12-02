## Timeline

| #   | Topics                  | Data    | Essential commands                                           | Slides                              |
|:----|:------------------------|---------|:-------------------------------------------------------------|-------------------------------------|
| 1   | **Stata**               |         | Folder navigation:    `cd`, `ls`, `mkdir`                    | **Introduction**                    |
|     |                         |         | File navigation:      `browse`, `do edit`                    |                                     |
|     |                         |         | Command execution:    `do`, `run`, `log`                     |                                     |
|     |                         |         | Command installation: `adopath`, `ssc install`               |                                     |
| 2   | **Datasets**            | NHIS    | Data load:            `use`, `clear`, `svyset`               | [Project timeline][planning]        |
|     |                         |         | Data description:     `lookfor` `d`, `codebook`, `ren`       |                                     |
|     |                         |         | Missing values:       `count`, `li`, `in`, `misstable`       |                                     |
|     |                         |         | Subsetting:           `keep`, `drop`, `if`, `mi()`           |                                     |
| 3   | **Variables**           | WVS     | Summarizing:          `su`, `fre`, `tab`, `tabstat`, `bys`   | [Project registration][projects]    |
|     |                         |         | Tabulating:           `tab, gen()`, `tab, summ()`, `table`   |                                     |
|     |                         |         | Recoding:             `gen`, `replace`, `recode`, `irecode`  |                                     |
|     |                         |         | Encoding:             `la`, `decode`, `encode`               |                                     |
| 4   | **Distributions**       | NHIS    | Density:              `hist`, `kdensity`, `gr hbox`          | [Project template][template]        |
|     |                         |         | Normality:            `symplot`, `pnorm`, `qnorm`, `gladder` |                                     |
| 5   | **Estimation**          | NHIS    | Confidence intervals: `ci`, `prop`, `serrbar`                | **Draft No. 1**                     |
|     |                         |         | Project tools:        `stab`, `repl`                         |                                     |
| 6   | **Comparison**          | ESS     | Comparing means:      `ttest`, `prtest`, `gr dot`, `gr bar`  |                                     |
|     |                         |         | Proportions:          `tab, chi2`, `tabchi`, `spineplot`     |                                     |
| 7   | **Correlation**         | QOG     | Correlation coefficients:  `corr`, `pwcorr`, `mkcorr`        |                                     |
|     |                         |         | Correlation matrixes:      `sc`, `gr mat`                    |                                     |
| 8   | **Simple regression**   | QOG     | Simple linear regression:  `reg`, `i.`, `predict`, `rvfplot` |                                     |
|     |                         |         | Visualization:             `lfit`, `lfitci`, `lowess`        |                                     |
| 9   | **Multiple regression** | ESS     | Standardized coefficients: `beta`                            | **Draft No. 2**                     |
|     |                         |         | Model interpretation:      `leanout`, `estout`               |                                     |
| 10  | **Logistic regression** | ESS     | Log-odds, odds ratios:   `tabodds`, `logit`                  |                                     |
|     |                         |         | Marginal effects:        `margins`, `marginsplot`            |                                     |
| 11  | **Diagnostics**         | QOG     | Residuals:                  `rsta`, , `avplot`               |                                     |
|     |                         |         | Interactions:               `c.`, `#`                        |                                     |
| 12  | **Extensions**          | GSS     | Ordered logistic regression: `ologit`                        | **Final paper**                     |
|     |                         |         | Corrected standard errors: `bootstrap`, `cluster`, `xt`      |                                     |

[planning]: http://goo.gl/BJHkQ
[projects]: http://goo.gl/brYmB
[template]: http://goo.gl/7u8oa

## Instructions

Please upload your paper as a **PDF document** and your code as a **Stata do-file** to your ENTG group. **Name the file as in these examples**:

    Briatte_Petev_1.do
    Briatte_Petev_1.pdf (first draft)
    
    Briatte_Petev_2.do
    Briatte_Petev_2.pdf (second draft)
    
    Briatte_Petev_final.do
    Briatte_Petev_final.pdf (final paper)

Use your family names in alphabetical order, separated by underscores. Add a version indicator at the end. Add updates as `_2.1`, `_2.2` etc.

TODO:

- add exp() and lowess, remove rvpplot and finalize slides for week8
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
