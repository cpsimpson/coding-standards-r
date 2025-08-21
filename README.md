
# R Package Usage Standards (Research & Analysis)

This repository contains lightweight, opinionated standards for managing R packages in research code.
It focuses on **reproducibility**, **clarity**, and **clean namespaces**. Copy this folder into your
project (or `git submodule` it) and adapt as needed.

## Contents
- `01-loading.md` — Loading strategy and when to attach
- `02-conflicts.md` — Handling function name conflicts
- `03-reproducibility.md` — Pinning package versions with `renv`
- `04-bootstrapping.md` — Ensuring installs when `renv` isn't used
- `05-session-info.md` — Recording the package/session environment
- `06-namespace-hygiene.md` — Keeping the global search path tidy
- `07-quarto-setup.md` — Recommended Quarto/R Markdown setup
- `08-script-template.md` — Minimal .R script template
- `09-tldr.md` — Short rules you can paste into any repo
- `.Rprofile` — Activates `renv` if present
- `.gitignore` — Sensible ignores for analysis projects

## Quick start
1. (Recommended) Initialize renv:
   ```r
   install.packages("renv")
   renv::init()
   ```
2. Read the standards files and adapt to your project.
3. Commit `renv.lock` and these standards to version control.


---

## Extras
- `LICENSE` — MIT for code
- `LICENSE-docs-CC-BY-4.0.txt` — CC BY 4.0 for documentation
- `CONTRIBUTING.md` — How to propose changes
- `.github/CODEOWNERS` — Default ownership (replace with your handle)
- `.github/PULL_REQUEST_TEMPLATE.md` — Reviewer-friendly PR checklist
- `demo-quarto/` — Minimal Quarto project using the setup chunk
