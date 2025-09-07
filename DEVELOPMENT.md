# Development

Simple, effective workflow used across all [wibb36 repos](https://github.com/wibb36?tab=repositories).

## Branches
- PR base → `canary` (integration).
- Stable → `main` (releases cut from `main`).
- npm (when applicable): `canary` → `@canary`; `main` → `latest`.
See PR flow in `CONTRIBUTING.md`.

## Commiting
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/); reference the Issue (e.g., `feat(api): add pagination (#123)`).
> Tools like [Commitizen](https://commitizen-tools.github.io/commitizen/) (`cz`) are helpful.

## Quality
- Pre‑commit → format + lint. Pre‑push → tests (typecheck if present).
- Security issues → [SECURITY.md](SECURITY.md) (never a public Issue).

## Conduct
Participation is governed by the Contributor Covenant — see [CODE_OF_CONDUCT](./CODE_OF_CONDUCT.md).

## Governance
Roles, decision‑making, and project management → see [GOVERNANCE.md](./GOVERNANCE.md).
