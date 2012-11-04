A bunch of setup utilities:

    srqm contents | packages | settings | redirect | demo [, clean update nolog]

During the course, the commands are run at startup by the `profile.do` file of the `SRQM` folder, which itself is run at startup a `profile.do` file created in the Stata application folder. The commands are run in the following order:

    srqm contents 
    srqm packages 
    srqm settings 
    srqm redirect

All commands are coded so that students are only required to `run profile` from the `SRQM` folder once to setup a computer for the course (there are usually some issues, however, with admin privileges and online connections).

## `srqm contents`

Checks teaching folder integrity, quits if missing files (useful to make sure that the `SRQM` folder is fine).

- if run with `clean`, removes workfiles from the course (useful to test do-files and clean up afterwards)
- if run with `update`, replaces datasets with their ZIP archives (useful when students overwrite them)

## `srqm packages`

Checks whether all commands for the course have been properly installed from SSC or from somewhere else. If online, attempts to download and install missing commands.

- If run with `clean`, removes all additional packages from Stata (useful for testing purposes)
- If run with `update`, force updates all commands.

## `srqm settings`

Checks `memory` on Stata ≤ 11, whether `more` is set to `off` and other similar Stata settings.	Sets the graph scheme to `burd` (part of the `Programs` folder).

- If run with `clean`, reverts settings to Stata defaults (useful for testing purposes or uninstallation)
- If run with `update`, adjusts all settings whatever their past values

## `srqm redirect`

Checks whether the `SRQM` folder can still be found by following the `$srqm_wd` macro set by the `profile.do` file of the Stata application folder. If not, creates or replaces that file.

- If run with `clean`, removes the `profile.do` file (useful for uninstallation)
- If run with `update`, force replaces the file

## `srqm demo`

Runs the whole course.

- If run with `clean`, runs `srqm contents, clean nolog` afterwards.
- If run with `update`, first runs the typical `profile.do` startup sequence:

These utilities hold up the course material together and limit software issues during class. Students never rarely get to run the utilities directly but get to learn how to use the `[[stab]]` and `[[repl]]` teaching utilities. At the end of the course, they run `srqm redirect, clean` to unlink Stata from the `SRQM` folder.
