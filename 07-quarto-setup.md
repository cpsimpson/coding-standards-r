
# 07 — Quarto / R Markdown Setup

Use a setup chunk like this:

```r
#| label: setup
#| include: false
options(warn = 1)  # show warnings as they occur
if (requireNamespace("renv", quietly = TRUE)) renv::activate()

suppressPackageStartupMessages({
  library(dplyr)
  library(conflicted)
})

conflict_prefer("filter", "dplyr")
conflict_prefer("lag", "dplyr")
```
