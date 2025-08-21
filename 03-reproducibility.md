
# 03 — Reproducibility with renv

Pin exact package versions so the analysis can be rebuilt.

```r
install.packages("renv")
renv::init()       # create renv.lock
renv::snapshot()   # update lockfile after adding/removing packages
renv::restore()    # install exact versions from lockfile
```

- Commit `renv.lock` to version control.
- In Quarto/Rmd setup chunks, activate renv when present:
```r
if (requireNamespace("renv", quietly = TRUE)) renv::activate()
```
