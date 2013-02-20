Here's a short list of issues with the teaching material and how to solve them.

### Incompatible datasets

The course used Stata 12 datasets until 2013. These will not open on older versions of Stata.

- Fix #1: download the datasets again.
- Fix #2: run the `dataprep` ado-file (loads with the course; will fix all but `ess2008` and `nhis2009`).

### Limited disk space

The course requires approximately 100MB of disk space, and Stata itself requires around 500MB of disk space. Disk errors might occur if you run either at low disk space.

- Fix #1: increase disk space to 1GB, ideally to 2GB or more.
- Fix #2: run from a USB key, perhaps.

### Limited memory

The course setup set `memory` to 500MB on Stata < 12, which might fail on very old computers.

- Fix: increase the amount of RAM on your computer; 1GB should be fine.

### Limited versions of Stata

Small Stata will not be able to open large datasets.

- Fix: switch to a flavour of Stata that supports unlimited observations (IC/MP/SE).

### Updating the `tab_chi` package

Week 6: the package update loop fails to see `tab_chi` because the command is called `tabchi`.

- Fix #1: none needed (the loop works, it just checks `tab_chi` even if it installed).
- Fix #2: the course setup contains a small fix that avoids that issue at startup.

### Renaming multiple variables with `ren`

Weeks 8, 12: the `ren` group command fails on Stata < 12.

- Fix #1: change the code to `ren `old new` for each variable. Your line numbers will change from the course do-file.
- Fix #2: edit the code to `renvars oldlist \ newlist` and run after installing `renvars` (`ssc install renvars`).

### Graphs with the `burd` scheme

Some of the graphs produced with the `burd` scheme used in the course are probably ugly or hard to read if you're color-blind.

- Fix #1: let me know and I'll take advice from a visualization expert to adjust the color scheme.
- Fix #2: use `set scheme s2color` to revert to the default Stata scheme, or use another scheme of your choice.