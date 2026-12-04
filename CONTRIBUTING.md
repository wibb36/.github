# Contributing
I want to make contributing to my projects as easy and transparent as possible.

## Purpose
How to contribute across all my repos. Individual repos may add specifics.

## Projects
- Discussion → Issue → PR (tracked in GitHub Projects).
- Each PR links one Issue; feature PR base → `canary`; promotion PR base → `main`.

## Issues
- Use Issues to track tasks/bugs.
- Search existing Issues and Project tasks first.
- Include Goal, Context, Acceptance; add repro/logs for bugs.
- Use the provided templates and labels.

> 🔒 If your issue relates to **security or vulnerabilities**, please refer to [SECURITY.md](./SECURITY.md) never opening a public issue.

## Ideas
Use Discussions for ideas/design. Be constructive and respectful.

## Development
All changes → PRs. See [DEVELOPMENT.md](./DEVELOPMENT.md) for setup and tooling.

 
## Pull Requests ("PR")
- Target `canary` for implementation and `main` for promotion from the same repository’s `canary`.
- Link one actual issue per PR using the repository's preflight convention. For v2, use
  `Refs #N` on its own line, replacing N with the issue number. Legacy v1 recognizes
  closing keywords such as `Fixes #N`. Use a closing keyword only when closure is intended;
  flag a v1 limitation to the maintainer if the issue must remain open.
- Branch per change (e.g., `feat/*`, `fix/*`, `chore/*`).
- Conventional Commits.
- Lint/format → pass; Tests → updated/passing.
- Docs → update when behavior/APIs change.

## Automation
- CI → GitHub Actions runs lint/tests; keep CI green.
- AI → Agents may assist via PRs; maintainer review required (see [GOVERNANCE.md](GOVERNANCE.md)).

## Governance
Roles and decisions → see [GOVERNANCE.md](./GOVERNANCE.md).

## Translations
All translation efforts happen through a dedicated platform (to be announced, e.g. Transifex).  

If you’d like to contribute translations now, please open an issue or discussion so we can coordinate.

## Conduct
Participation follows the Contributor Covenant — see [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## License
Contributions follow this project’s [LICENSE](./LICENSE).
