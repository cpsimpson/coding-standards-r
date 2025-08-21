
# 02 — Handling Conflicts

Prefer explicit calls (`pkg::fun()`). If you attach packages, use **conflicted** to make ambiguities fail fast.

```r
library(conflicted)
conflict_prefer("filter", "dplyr")
conflict_prefer("select", "dplyr")
conflict_prefer("lag", "dplyr")
```

Even with `conflicted`, keep using `pkg::fun()` for names likely to collide (`stats::filter` vs `dplyr::filter`, `MASS::select` vs `dplyr::select`).
