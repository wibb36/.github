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
- Link one repository issue with `Refs #N` on its own line. The v2 preflight verifies the
  issue exists. Legacy preflight also recognizes closing keywords such as `Fixes #N`.
- Branch per change (e.g., `feat/*`, `fix/*`, `chore/*`).
- Conventional Commits.
- Lint/format → pass; Tests → updated/passing.
- Docs → update when behavior/APIs change.

## Automation
- CI → GitHub Actions runs lint/tests; keep CI green.
- AI → Agents may assist via PRs; maintainer review required (see [GOVERNANCE.md](GOVERNANCE.md)).

### Pull request checks

The legacy preflight and Conventional Commit title workflows run on PR open, reopen, edit and
synchronize. They use the read-only PR event and do not check out contributor code. GitHub
may require approval for fork runs or wait for merge conflicts to be resolved.
Legacy preflight now publishes a job summary. Existing sticky comments receive no further updates.
Reusable callers retain the same inputs and defaults. The title check needs pull request read
access. Legacy preflight uses no token, honors the configured integration branch and fails on
findings when its string input `enforce` is `'true'`. Direct legacy runs remain advisory.

This repository calls v2 by relative workflow path so a PR exercises its proposed caller and
callee together. It requires contents and issues read access. The sole bootstrap for PR #2
expects v2 to reject its feature-to-main route and verify issue #1. A separate job checks those
results, the approved repository, branches and prior main revision. Other PRs use strict v2.
Before merging, inspect the hosted jobs for the current revision, check live branch tips and
obtain owner approval. A skipped job or a run with zero jobs provides no acceptance evidence.

## Governance
Roles and decisions → see [GOVERNANCE.md](./GOVERNANCE.md).

## Translations
All translation efforts happen through a dedicated platform (to be announced, e.g. Transifex).  

If you’d like to contribute translations now, please open an issue or discussion so we can coordinate.

## Conduct
Participation follows the Contributor Covenant — see [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## License
Contributions follow this project’s [LICENSE](./LICENSE).
