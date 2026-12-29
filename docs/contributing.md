# Adding a new project

1. Create a scoped branch from main. Use original or properly licensed content.
2. Start with a README: objective, role, architecture, prerequisites, implementation, validation and teardown.
3. Keep source code, tests and infrastructure in separate folders; use sample configuration with placeholders.
4. Before committing, inspect diffs for API keys, passwords, account IDs, ARNs, resource IDs, customer identifiers, contact data and screenshots with sensitive console details. Use a secret scanner locally and in CI. Do not rely on .gitignore alone.
5. Run local tests; distinguish observed outcomes from expected results. Never claim production readiness based on a lab.
6. If cloud testing is necessary, use a dedicated sandbox, least-privilege roles, cost controls and explicit teardown instructions.
7. Open a pull request. Review it before merging. Add a portfolio link only after the project page exists.

Suggested structure:

```text
projects/<project-slug>/
  README.md
  src/             # original implementation, when available
  infra/           # declarative infrastructure, when available
  tests/           # automated tests, when available
  docs/            # diagrams and redacted runbooks
```

Do not publish team code or course materials without appropriate permission. Never use real credentials or customer data in demonstrations.
