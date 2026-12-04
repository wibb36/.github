# Development

Simple, effective workflow used across all [wibb36 repos](https://github.com/wibb36?tab=repositories).

## Branches
- PR base → `canary` (integration).
- Stable → `main` (releases cut from `main`).
- npm (when applicable): `canary` → `@canary`; `main` → `latest`.
See PR flow in `CONTRIBUTING.md`.

## Commits
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/); reference the Issue (e.g., `feat(api): add pagination (#123)`).
Tools like [Commitizen](https://commitizen-tools.github.io/commitizen/) (`cz`) are helpful.

## Quality
- Pre‑commit → format + lint. Pre‑push → tests (typecheck if present).
- Security issues → [SECURITY.md](SECURITY.md) (never a public Issue).

## Conduct
Participation is governed by the Contributor Covenant — see [CODE_OF_CONDUCT](./CODE_OF_CONDUCT.md).

## Governance
Roles, decision‑making, and project management → see [GOVERNANCE.md](./GOVERNANCE.md).

A repository can adopt Commitizen for message preparation and Commitlint for independent validation.
For supervised work, prepare the message in dry-run mode and obtain approval before committing.
Where Changesets is adopted, it alone prepares the semantic version and changelog. Keep release
preparation, staging acceptance and authorization to distribute separate.
