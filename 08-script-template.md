
# 08 — Minimal .R Script Template

```r
#!/usr/bin/env Rscript

# --- Project env ---
if (requireNamespace("renv", quietly = TRUE)) renv::activate()

# --- Minimal attaches for readability ---
suppressPackageStartupMessages({
  library(dplyr)
  library(readr)
})
# Use :: for everything else (e.g., ggplot2::ggplot)

# --- Analysis ---
dat <- readr::read_csv("data/clean.csv")

summ <- dat |>
  dplyr::group_by(group) |>
  dplyr::summarise(mean_x = mean(x, na.rm = TRUE), .groups = "drop")

p <- ggplot2::ggplot(dat, ggplot2::aes(x, y)) + ggplot2::geom_point()
ggplot2::ggsave("outputs/scatter.png", p, width = 5, height = 4, dpi = 300)

# --- Provenance ---
if (requireNamespace("sessioninfo", quietly = TRUE)) {
  sessioninfo::session_info() |> capture.output(file = "outputs/session_info.txt")
} else {
  sink("outputs/sessionInfo.txt"); sessionInfo(); sink()
}
```
