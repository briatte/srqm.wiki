The course utilities are located in the [`setup`](https://github.com/briatte/srqm/tree/master/setup) folder. Use `which` to get short descriptions of each utility.

# WORKFLOW

- `profile.do` (Stata applicaton folder)
- `profile.do` (SRQM folder)
  1. __set global variables__ (macros), including `$SRQM_WD` (working directory)
  - __open course log__ at `srqm.log`
  - __configure Stata__ – set `memory`, `maxvars`, etc.
  - __check course folders__ (`setup/`, `code/`, `data/`)
    - if fail, stop
  - __check link__ to SRQM folder from Stata application folder (routine: `srqm_link.ado`)
  - __check packages__ (routine: `srqm_pkgs.ado`)
  - __check folder contents:__
    - __setup:__ check all course utilities are present (routine: `srqm.ado`)
      - TODO: if not, download them from SRQM remote access point?
    - __code:__ check all course do-files are present (routine: `srqm_scan.ado`)
      - if not, download them from SRQM remote access point (routine: `srqm_copy.ado`)
    - __data:__ check all course datasets are present
      - if not, unzip the backup copy (routine: `srqm_scan.ado`)
      - if no backup copy, try to assemble from source (routine: `srqm_data.ado` + `data_*` do-files + `srqm_datamake.ado` + `srqm_datatrim.ado`)
      - if fail, stop

# COMMANDS

## `sbar`

__Experimental.__ Produces categorical plots that use colored gradients to draw the bars. Relies on Nick Cox's `catplot` command.

Type `sbar_demo` for an example, or see [this blog post][srqm-sbar].

[srqm-sbar]: http://srqm.tumblr.com/post/44705634349/plotting-survey-data-a-wrapper-for-catplot

## `srqm_data`

Prepares the [course datasets][srqm-data] from the original ones (if available). All datasets are saved in Stata 9/10 format for backward compatibility.

Uses the `srqm_datamake` and `srqm_datatrim` subroutines.

[srqm-data]: https://github.com/briatte/srqm/blob/master/data/README.md

## `srqm_demo`

Runs the course do-files, separately or sequentially.

* Use the `s()` option to select the sessions to run, as in `s(1/12)` to run the entire course.
* Use the `test` option to perform a clean run of the course that tests the `require` package calls
* Use the `wipe` option to clean all workfiles at the end of the demo
* You can `log` that command by passing a `using` argument to it.

## `srqm_copy`

Downloads the course material from a personal server address to the course folders. Used in class to distribute updated versions of the code, programs and slides for the course.

* `.pdf` files are assumed to be slides and are downloaded to the `code` folder
* `.zip` files are assumed to be zipped datasets and are downloaded to the `data` folder
* `.ado` files are assumed to be utilities and are downloaded to the `setup` folder

Type `srqm_get demo.do` for an example.

## `srqm`

Signs the architecture of the `SRQM` folder, a.k.a the '[Teaching Pack](http://f.briatte.org/srqm/)', which contains the course material. All `srqm` commands should be run with this folder set as the working directory.

* Use `srqm` to print a list of settings that includes the four global macros set by the course utilities:
  * `$srqm_wd` contains the path to the `SRQM` folder
  * `$srqm_folders` contains the name of the `code` and `data` folders
  * `$srqm_datasets` contains the names of the datasets used by the course do-files
  * `$srqm_packages` contains the names of the packages used by the course do-files
* Use the `verbose` option to show a detailed list of what gets loaded from the `setup` folder.

## `srqm_link`

Checks whether Stata is being told to automatically run from the `SRQM` folder by checking the folder path to the global macro `$srqm_wd`. If this is not the case, the macro is written into a `profile.do` file located in the Stata application folder.

The `profile.do` file saved to the Stata application folder acts as a symbolic link that also runs the `profile.do` file from the SRQM folder, which modifies some Stata settings and performs further integrity checks on the course setup with `srqm_scan` and `srqm_pkgs`.

This command requires to run Stata as administrator on Windows Vista and 7, or it will fail due to a [system restriction](http://www.stata.com/support/faqs/windows/updating-on-vista/) in recent versions of Windows.

* Use the `clean` option to suppress the link between Stata and the `SRQM` folder.
* Use the `force` option to force the creation of the link.

## `srqm_pkgs`

Checks whether the additional Stata packages used in the course do-files have been installed and installs them if necessary. The packages include the [BuRd][burd] graph scheme, which was developed for the course.

[burd]: https://github.com/briatte/burd/

This command requires Internet access to execute properly. It will try to run as quickly as possible by skipping packages that are [already installed][statalist-tip]. This behaviour can be overriden by passing the `force` option.

[statalist-tip]: http://www.stata.com/statalist/archive/2009-12/msg00461.html

* Use the `clean` option to uninstall all course packages.
* Use the `force` option to force package installation.
* Use the `extra` option to install some extra packages not used in the course do-files.
* Use the `s2color` to reset the color scheme after removing the course packages.
* Use the `quiet` option to make the utility less verbose.

## `srqm_scan`

Checks whether the `data` and `code` folders exist in the `SRQM` folder, and restores the course datasets from their `ZIP` archives if they have been deleted.

## `srqm_wipe`

Cleans up the `SRQM` folder by erasing temporary workfiles (logs and tables) produced by the course do-files.

## `stab`

Produces summary statistics and correlation matrix tables in plain text format, for maximum compatibility with external editors like Google Documents. Relies on Ben Jann's `estout` command.

Type `stab_demo` for an example, or see [this blog post][srqm-sbar].

[srqm-sbar]: http://srqm.tumblr.com/post/52045763465/one-line-summary-statistics-table-a-wrapper-for

## `utils`

Undocumented shortcut commands that slightly modify the behaviour of a few built-in Stata commands.

* `find`: a quicker `lookfor` command.
* `load`: a quicker `use` command.
* `wipe`: a logfile cleaner.
* `updates`: check for package updates.