# .github agent handbook

## Project overview for agents

Languages identified from repository files: No source language was identified from repository files. Manifests present: No package manifest is present at the repository root.

## Build, test, and verification commands

- No build or test runner is configured at the repository root.
- No automated test suite is configured.

## Repository structure

- `.github/`: `CODEOWNERS`, `PULL_REQUEST_TEMPLATE.md`, and
  `ISSUE_TEMPLATE/` (`bug_report.md`, `feature_request.md`, `config.yml`)
- `docs/`: `DOCUMENTATION_RULES.md`
- `profile/`: `README.md` (the organization profile)
- `assets/`: `readme-banner.png` (organization profile banner)
- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `LICENSE`
- `LICENSE-GUIDANCE.md`
- `README.md`
- `SECURITY.md`
## Code style and conventions

- Follow the conventions established in the existing source files.
- No linter is configured.

## Boundaries and prohibitions

- MUST comply with [the documentation rules](./docs/DOCUMENTATION_RULES.md).
- MUST NOT commit secrets, credentials, or generated build output.
- MUST NOT disable tests or bypass configured checks to make a change pass.

## Authoritative documentation references

- [Documentation rules](./docs/DOCUMENTATION_RULES.md)
- [Repository README](./README.md)
- [Changelog](./CHANGELOG.md)
