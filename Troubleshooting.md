Here's a short list of issues with the teaching material and how to solve them.

### Restricted admin rights

The course setup installs new commands in system files, which will not work on computers with limited administrative privileges.

- Fix: copy the `SRQM` folder to a USB key, set it it as your working directory and type `run profile`.

### Limited disk space

The course requires approximately 100MB of disk space, and Stata itself requires around 500MB of disk space. Disk errors might occur if you use either at low disk space.

- Fix #1: increase disk space to 1GB, ideally to 2GB or more.
- Fix #2: run the course from a USB key, if your computer is still usable with so little available disk space.

### Limited memory

The course setup set `memory` to 500MB on Stata < 12, which might fail on very old computers.

- Fix: increase the amount of RAM on your computer; 1GB should be fine.

### Limited versions of Stata

Small Stata will not be able to open large datasets.

- Fix: switch to a flavour of Stata that supports unlimited observations (IC/MP/SE).

### Updating the `tab_chi` package

The package update loop in `week6.do` might to understand that `tab_chi` is installed because the command and the package are named differently.

- Fix: the code in both `week6.do` and the course setup contains a workaround.

### Renaming multiple variables with `ren`

The `ren` command used on grouped variables in `week8.do` and `week12.do` fails on Stata < 12.

- Fix #1: change the code to `ren `old new` for each variable. Your line numbers will change from the course do-file.
- Fix #2: install the `renvars` command with `ssc install renvars`, change the code to `renvars oldlist \ newlist` and run.

### Graphs with the `burd` scheme

Some of the graphs produced with the `burd` scheme used in the course are hard to read if you're color-blind.

- Fix: use `set scheme s2color` to revert to the default Stata scheme, or use another scheme of your choice.
