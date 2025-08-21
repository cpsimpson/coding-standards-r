# Contributing

Thanks for helping improve these standards!

## How to contribute
1. Create a branch for your change.
2. If you propose new guidance, add a short rationale and at least one runnable example.
3. Update or add references in the relevant markdown file(s).
4. Run the Quarto demo (optional) to ensure the setup code still works.
5. Open a Pull Request using the provided template.

## Style guide
- Be concise but explicit; prefer runnable code snippets over prose.
- Use `pkg::fun()` in examples unless demonstrating `library()`.
- Keep lines ≤ 100 chars where practical.
- Prefer base R piping `|>` in new examples; dplyr `%>%` is fine when it aids readability.
- For optional dependencies inside functions, prefer `requireNamespace()`.

## Versioning
No releases are tagged here; changes are additive. If you make backward-incompatible changes,
note them clearly in the PR description.

## License
- **Code** is under MIT (see `LICENSE`).
- **Documentation** is under CC BY 4.0 (see `LICENSE-docs-CC-BY-4.0.txt`).
