
# 01 — Loading Packages

**Default rule:** Prefer `pkg::fun()` for clarity and reproducibility.  
**Attach** (via `library()`) only when you'll call many functions from a single package and the readability gain outweighs name-conflict risk.

## `library()` vs `require()` vs `requireNamespace()`
- `library(pkg)`: attach package (error if missing). Good for interactive use and readability, but introduces potential conflicts.
- `require(pkg)`: attaches, returns `FALSE` instead of error if missing. Avoid for mandatory deps in scripts; silently continuing can hide problems.
- `requireNamespace("pkg", quietly = TRUE)`: does **not** attach; checks availability. Use inside your own functions when a package is optional.

## Examples
```r
# Explicit use (preferred)
p <- ggplot2::ggplot(df, ggplot2::aes(x, y)) + ggplot2::geom_point()

# Attaching for readability (sparingly)
library(dplyr)
df %>% group_by(group) %>% summarise(mean_x = mean(x, na.rm = TRUE))

# Optional dependency inside a function
my_plot <- function(df) {
  if (!requireNamespace("ggplot2", quietly = TRUE)) {
    stop("Package 'ggplot2' required. Install with install.packages('ggplot2').")
  }
  ggplot2::ggplot(df, ggplot2::aes(x, y)) + ggplot2::geom_point()
}
```
