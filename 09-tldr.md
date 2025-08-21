
# 09 — TL;DR Rules

- Use `pkg::fun()` by default.
- Attach sparingly for readability; manage conflicts explicitly (prefer **conflicted**).
- Pin versions with **renv**; snapshot/restore regularly and commit `renv.lock`.
- Inside functions, use `requireNamespace()` for optional dependencies.
- Record `sessionInfo()` or `sessioninfo::session_info()` outputs.
