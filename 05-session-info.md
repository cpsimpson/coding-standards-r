
# 05 — Documenting Package/Session Info

Record versions used in each run; include in appendices/supplementary materials.

```r
# Base R
sink("outputs/sessionInfo.txt"); sessionInfo(); sink()

# More detailed
if (!requireNamespace("sessioninfo", quietly = TRUE)) install.packages("sessioninfo")
sessioninfo::session_info() |> capture.output(file = "outputs/session_info.txt")
```
