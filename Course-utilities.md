> __Note:__ this page is my attempt to document as precisely as possible the codebase of the SRQM course. Developing the course utilities documented below has taught me a fair share of Stata programming, and has allowed me (and others) to run the course rather smoothly [over the years](course-history), using many different versions of Stata on a vast array of student and university machines. You should probably not be reading this page, unless you are interested in adapting the course to your own needs. Please do not report the insane amount of technical details below to my employer, parents or psychiatrist.

## Contents

The SRQM course relies on the [`profile.do`][profile] file located at the root of the `SRQM` folder, which itself relies on a set of ado-files located in the [`setup/`][repo-setup] folder.

[profile]: #profile.do
[repo-setup]: /briatte/srqm/tree/master/setup

The following 'core' utilities are used to set up Stata for the course:

- [`srqm`][srqm]: check the integrity of the course utilities
- [`srqm_data`][srqm_data]: restore and/or prepare the course datasets
- [`srqm_grab`][srqm_grab]: add files to the course material by copying them from a remote source
- [`srqm_link`][srqm_link]: link to the `SRQM` folder from the Stata application folder
- [`srqm_pkgs`][srqm_pkgs]: install Stata packages used in the course
- [`srqm_scan`][srqm_scan]: check the integrity of the course material (data and code)

[srqm]: #srqm
[srqm_data]: #srqm_data
[srqm_grab]: #srqm_grab
[srqm_link]: #srqm_link
[srqm_pkgs]: #srqm_pkgs
[srqm_scan]: #srqm_scan

Some additional utilities are used for testing the course material:

- [`srqm_demo`][srqm_demo]: run the course do-files
- [`srqm_wipe`][srqm_wipe]: clean up common temporary files

[srqm_demo]: #srqm_demo
[srqm_wipe]: #srqm_wipe

The [`setup/`][setup] folder also contains some utilities that are not prefixed with `srqm_*`:

- [`debug.do`][debug]: a do-file to help students report issues with their setup
- [`require.do`][require]: a do-file to check whether specific Stata packages are installed
- [`utils.ado`][utils]: various short utilities, some of which are used by other course utilities
- [`sbar`][sbar] and [`stab`][stab]: 'simple' utilities targeted at students

[debug]: #debug.do
[require]: #require.do
[utils]: #utils.ado
[sbar]: #sbar
[stab]: #stab

Last, the [`setup/dev/`][repo-setup-dev] folder contains even more work-in-progress code, most of which is completely undocumented and will probably never leave that folder.

[repo-setup-dev]: /briatte/srqm/tree/master/setup/dev

Notes:

- All commands above are intended to be run from the `SRQM` folder, within the context of the SRQM course. Some of the utilities not prefixed with `srqm_*` might also be useful outside of the course, even though they have never been released separately from it.

- In Stata, use `which` to get descriptions of each utility, including common usage and optional arguments. Alternatively, type `srqm, v` or `srqm, verbose` to get descriptions for all utilities located in the [`setup`][setup] folder.

## `profile.do`

__Note:__ this section is about the `profile.do` file found in the `SRQM` root folder. The `profile.do` file found in the [`setup/`][setup] is a different file: see [`srqm_link`][srqm_link].

In the first week of class, students are instructed to type `run profile` after setting the working directory to the `SRQM` folder. This executes the `profile.do` file located in the `SRQM` folder, which does the following:

1. Set the [global macros used by the course][course-macros]
2. Open a log file at `srqm.log` (see `$SRQM_LOGFILE` in the [course macros][course-macros])
3. Set some Stata system parameters: `memory` (on Stata 11-), `maxvars`, `more`, etc.
4. Run [`srqm_scan`][srqm_scan] to check the integrity of the [`setup/`][setup], `code/` and `data/` course folders
5. Run [`srqm_link`][srqm_link] to check or create a link to the `SRQM` folder from the Stata application folder
6. Run [`srqm_pkgs`][srqm_pkgs] to check that all course-required packages are installed
7. Print a 'hello' message to welcome students to the course

[course-macros]: #course-macros

Notes:

- The code in `profile.do` is executed on every startup, which ensures that the course material stays complete and functional throughout the semester. If something goes missing at any point, the code will try to restore the files; see [`srqm_scan`][srqm_scan] in particular.

- The code in `profile.do` and in [`srqm_scan`][srqm_scan] will generate 'fatal' errors when the course material is incomplete and could not be restored one way or another. This happens from time to time when students try to install the course on a saturated hard drive, which results in only part of the course material being copied.

## Course macros

The following (global) macros/variables are set in [`profile.do`][profile].

### Course folders

- __`$SRQM_WD`__: path to the `SRQM` folder
  - used by [`srqm_link`][srqm_link] to set the working directory at startup
  - also used by [`srqm`][srqm], [`srqm_data`][srqm_data] and [`srqm_grab`][srqm_grab]
- __`$SRQM_FOLDERS`__: names of the `code/`, `data/` and [`setup/`][setup] folders
  - used by [`srqm`][srqm] and [`srqm_scan`][srqm_scan]
  - individual macros are also set:
    - __`$SRQM_CODE`__, used by [`srqm_scan`][srqm_scan]
    - __`$SRQM_DATA`__, used by [`srqm_scan`][srqm_scan]
    - __`$SRQM_SETUP`__, used by [`srqm`][srqm], [`srqm_link`][srqm_link] and [`srqm_scan`][srqm_scan]

### Course contents

- __`$SRQM_DATASETS`__: names of the datasets stored in the `data/` folder and used by the course do-files
  - used by [`srqm`][srqm], [`srqm_data`][srqm_data] and [`srqm_scan`][srqm_scan]
- __`$SRQM_PACKAGES`__: names of the Stata packages used by the course do-files
  - used by [`srqm`][srqm] and [`srqm_pkgs`][srqm_pkgs]

### Course utilities

- __`$SRQM_ADOFILES`__: paths to all course ado-files
  - used by [`srqm`][srqm]
- __`$SRQM_DOFILES`__: paths to all course do-files
  - used by [`srqm`][srqm]

### Course log files

- __`$SRQM_LOGFILE`__: relative path to the course log file (opens at startup)
- __`$SRQM_LOGNAME`__: name of the course log file

Those macros are not currently used outside of [`profile.do`][profile].

# SRQM course utilities

## `srqm`

Signs the architecture of the `SRQM` folder, a.k.a the 'Teaching Pack', by checking that all course utilities are present in the folder, and by printing information related to the [course macros][course-macros].

Notes:

- [TODO]: if utilities are absent, restore them via `srqm_grab`?

## `srqm_data`

Checks that the [course datasets][srqm-data] exist in the [`data/`][repo-data] folder.

[srqm-data]: /briatte/srqm/wiki/Data
[repo-data]: /briatte/srqm/tree/master/data

If a dataset is missing, `srqm_data` tries to restore it by looking for a zipped backup copy in that same folder. If no backup is found, it instead looks (in the same folder) for a 'data preparation' do-file named after the dataset, and runs it if it exists.

The 'data preparation' do-files in the [`data/`][repo-data] folder either download the raw data directly from the source, or do so from a [personal access point][access-point] – using [`srqm_grab`][srqm_grab] – when that is not possible. The do-files also download selected data codebooks and perform some minimal data preparation tasks, which vary from one dataset to another.

After running a 'data preparation' do-file, `srqm_data` will label and annotate the resulting dataset, remove any empty variables from it, and save it to the [`data/`][repo-data] folder, along with a zipped backup.

[access-point]: https://f.briatte.org/stata

See the [course datasets][srqm-data] page for further details.

Compatibility:

- All datasets are currently saved in Stata 12+ (`.dta-format 115`) format.
- Some datasets might contain more than 2,047 or 2,048 variables, which might be an issue with older versions and/or restricted ["flavours" of Stata](https://www.stata.com/products/which-stata-is-right-for-me/).
- The command requires an Internet connexion.

Notes:

- [TODO] Also download the dataset `_readme.txt` files if they are missing.
- See the following pages on variable restrictions in Small Stata and Stata IC:
  - https://www.stata.com/help.cgi?maxvar (Stata 15, max 2,048 for IC)
  - https://www.stata.com/help14.cgi?maxvar (max 2,047 for IC)
  - https://www.stata.com/help13.cgi?maxvar (max 2,047 for IC, 99 for Small)
  - https://www.stata.com/help12.cgi?maxvar (max 2,048 for IC)
- [TODO] Save the course datasets in
  - Stata 10/11 (`.dta-format 114`) format, for better backward compatibility?
  - Stata 8/9 (`.dta-format 113`) format, for _maximum_ backward compatibility?
- See the following pages for information on the Stata `.dta-format`:
  - https://www.loc.gov/preservation/digital/formats/fdd/fdd000471.shtml
  - http://www.radyakin.org/transfer/saveto9/cs/index.htm
  - https://www.stata.com/help.cgi?dtaversion (Stata 15)
  - https://www.stata.com/help.cgi?saveold (Stata 15; can save in Stata 11-14) format)
  - https://www.stata.com/help14.cgi?dtaversion
  - https://www.stata.com/help14.cgi?saveold (can save in Stata 11-13 format)
  - https://www.stata.com/help13.cgi?dtaversion
  - https://www.stata.com/help13.cgi?saveold – saves in Stata 12 format
  - https://www.stata.com/help12.cgi?saveold – saves in Stata "9/10" (?) format
  - https://www.stata.com/help11.cgi?saveold – saves in Stata 8/9 format

## `srqm_demo`

__[TODO] old text, rewrite__

Runs the course do-files, separately or sequentially.

* Use the `s()` option to select the sessions to run, as in `s(1/12)` to run the entire course.
* Use the `test` option to perform a clean run of the course that tests the `require` package calls
* Use the `wipe` option to clean all workfiles at the end of the demo
* You can `log` that command by passing a `using` argument to it.

## `srqm_grab`

Downloads files from an online access point to the course folders. Sometimes used in class to distribute updated versions of the code, programs and slides for the course.

Compatibility:

- The [default access point][access-point] is set to allow HTTP connexions only, which means that this utility should work with older versions of Stata (12-).
- I was not able to support HTTPS connexions due to my server using an AES encryption scheme that is not supported by Stata 13.

Notes:

- Formerly called `srqm_copy`.
- [TOFIX] Type `srqm_get demo.do` for an example.

## `srqm_link`

__[TODO] old text, rewrite, and check Stata 12 option (see first note)__

Checks whether Stata is being told to automatically run from the `SRQM` folder by checking the folder path to the global macro `$SRQM_WD`. If this is not the case, the macro is written into a `profile.do` file located in the Stata application folder.

The `profile.do` file saved to the Stata application folder acts as a symbolic link that also runs the `profile.do` file from the SRQM folder, which modifies some Stata settings and performs further integrity checks on the course setup with `srqm_scan` and `srqm_pkgs`.

Compatibility:

- This command was written back in the days when Stata 11 (and possibly Stata 12) did not have an option to start in the last session's current working directory.

- On Windows Vista and above, the command requires running Stata as administrator, or it will fail due to a [system restriction][windows-admin-restriction] in recent versions of Windows.

[windows-admin-restriction]: http://www.stata.com/support/faqs/windows/updating-on-vista/

## `srqm_pkgs`

Checks whether the additional Stata packages used in the course do-files have been installed and installs them if necessary.

Compatibility:

- The command requires an Internet connexion.
- The command relies on the `pkgs` utility located in [`utils.ado`][utils].

Notes:

- The course packages include the [burd][burd] graph scheme, which was developed for the course.
- The command tries to run as quickly as possible by [skipping packages that are already installed][statalist-tip].
- When necessary, the command will try to bypass admin restrictions by cycling through several install locations.

[burd]: https://github.com/briatte/burd
[statalist-tip]: http://www.stata.com/statalist/archive/2009-12/msg00461.html

## `srqm_scan`

__[TODO] old text, rewrite__

Checks whether the `data/` and `code/` folders exist in the `SRQM` folder, and restores the course datasets from their `ZIP` archives if they have been deleted.

Folder-by-folder details:

- `code`: check all course do-files are present
  - [TOFIX] if not, tries to download them via [`srqm_grab`][srqm_grab]
  - [TODO] use GitHub as last-resort access point?
- `data`: check all course datasets are present
  - if not, unzip the backup copy (routine: `srqm_scan.ado`)
  - if no backup copy, try to assemble from source (routine: `srqm_data` + do-files in `data/` folder)

## `srqm_wipe`

A very short wrapper around `wipe` that cleans up the `SRQM` root and `code/` folders by erasing temporary files produced by the course do-files (log files and plaintext tables).

Notes:

- The command relies on the `wipe` utility located in [`utils.ado`][utils].

# 'Simple' utilities

The following utilities were written to help students with doing very basic things that can end up being painful to code in Stata.

## `sbar`

Produces categorical plots that use coloured gradients to draw the bars.

Notes:

- Experimental, not currently used in the course material.
- Relies on (and mostly wraps around) [Nick Cox's `catplot` command][catplot].
- Type `sbar_demo` for an example, or see [this blog post from 2013][srqm-sbar].

[catplot]: https://ideas.repec.org/c/boc/bocode/s431501.html
[srqm-sbar]: http://srqm.tumblr.com/post/44705634349/plotting-survey-data-a-wrapper-for-catplot

## `stab`

Produces summary statistics tables in plaintext format, for maximum compatibility with external editors like Google Documents.

Notes:

- __Used in the course do-files for Weeks 5, 9, 10, 11 and 12.__
- Relies on [Ben Jann's `estout` command][estout].
- Type `stab_demo` for an example, or see [this blog post from 2013][srqm-sbar].
- A [much older version][stabold] of this utility used to also produce correlation matrices.

[estout]: http://repec.sowi.unibe.ch/stata/estout/
[srqm-sbar]: http://srqm.tumblr.com/post/52045763465/one-line-summary-statistics-table-a-wrapper-for
[stabold]: https://gist.github.com/briatte/17ba14f384a8b694c6b46edc404bbdc8

# Other utilities

## `debug.do`

A do-file that produces a log file named `debug.log` in the `SRQM` folder, containing useful information to understand the machine on which it was executed.

This do-file is intended to help students report issues with their setup. It is very rarely used in practice, as most issues with running the course material boil down to either working directory issues or to insufficient hard drive space, which produces trickier issues like missing content and copy/write errors.

## `require.do`

A very simple wrapper around [`srqm_pkgs`][srqm_pkgs] that is used in the course do-files.

Towards the top of many course do-files, one will often find a line that reads like:

```stata
run setup/require fre spineplot
```

This line will first run [`srqm_scan`][srqm_scan] to check the integrity of the course material, and will then (quietly) check that the `fre` and `spineplot` Stata packages are installed.

## `utils.ado`

Mostly undocumented short commands:

- `find`: a quicker `lookfor` command
- `load`: a quicker `use` command
- `pkgs`: determines whether a folder can be used to install Stata packages
- `science`: a Viennese Easter egg
- `updates`: updates all installed packages
- `wipe`: clean up temporary files
