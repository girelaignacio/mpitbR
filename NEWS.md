# mpitbR 1.0.1

* This is the first release of `mpitbR` package. 

# mpitbR 1.0.1 (2024-10-27)

* Add a vignette explaining the basic usage of the package

# mpitb 1.0.2 (development version)

* `mpitb.set()` and `mpitb.est()` now work when called from within functions
  (arguments are no longer re-evaluated in the wrong environment).
* `mpitb.est()` with `cotoptions = "total"` now subsets the whole survey design,
  so changes over time work with more than two periods.
* Fixed a syntax error in annualized relative changes with more than two periods
  (`cotoptions = "insequence"`).
* `tvar` must now be coded 1, 2, ..., T; a clear error is raised otherwise.
