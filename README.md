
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


---

## GitHub Pages Deployment

This repository includes a GitHub Actions workflow that will build and publish the Quarto demo site
(`demo-quarto/`) to GitHub Pages.

### Setup
1. Make sure your default branch is `main`.
2. In your repository settings, enable **Pages** → **Deploy from a branch** and select `gh-pages`.
3. Push to `main`. The workflow (`.github/workflows/quarto-publish.yml`) will:
   - Render the Quarto site in `demo-quarto/`.
   - Deploy it to the `gh-pages` branch via `peaceiris/actions-gh-pages`.

The rendered standards will then be viewable at:
```
https://<your-username>.github.io/<your-repo>/
```


## GitHub Pages deployment

This repo is preconfigured to publish a Quarto website via **GitHub Pages** using Actions.

### Steps
1. Create a new GitHub repo (e.g., `r-package-standards`) and push these files.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Ensure your default branch is `main`. The workflow `.github/workflows/publish.yml` will render the site on each push to `main`.
4. (Optional) Replace the GitHub link in `_quarto.yml` navbar with your repo URL.
5. Visit the Pages URL shown in Settings once the workflow completes.

### Local preview
```bash
# Install Quarto: https://quarto.org/docs/get-started/
make preview
# or
quarto preview
```
