
# 06 — Namespace Hygiene

- Avoid `library(tidyverse)` unless you truly need the entire suite; load packages individually.
- Attach only the packages you use constantly.
- Avoid attaching overlapping ecosystems (e.g., `plyr` + `dplyr`) unless you've resolved conflicts.
- Attach packages at the **top** of scripts and in a consistent order.
- Keep using `pkg::fun()` for clarity where helpful.
