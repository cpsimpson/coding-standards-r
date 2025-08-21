
# 04 — Bootstrapping installs (when not using renv)

For quick scripts where you can't use `renv`, ensure packages are installed:

```r
ensure_packages <- function(pkgs) {
  missing <- setdiff(pkgs, rownames(installed.packages()))
  if (length(missing)) install.packages(missing)
  invisible(TRUE)
}

ensure_packages(c("dplyr", "readr", "ggplot2", "conflicted"))
```

Faster/resolved installs (optional):
```r
if (!"pak" %in% rownames(installed.packages())) install.packages("pak")
pak::pak(c("dplyr", "readr", "ggplot2", "conflicted"))
```
