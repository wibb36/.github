# Governance

How projects are managed, roles defined, and decisions made.

## Projects
- Source of truth → GitHub (Discussions, Issues, Projects, PRs).
- Flow → Discussion → Issue → PR → Merge → Release.
- Task = Issue; each PR/commit references its Issue (e.g., Fixes #123).
- Boards keep status at a glance (Backlog → In Progress → Review → Done).

## Roles
- Contributor: Opens Issues/PRs; follows the Code of Conduct.
- Collaborator: Triage, label, review; merges per rules; no force‑push to protected branches.
- Maintainer: Owns settings/releases; sets direction; final call on disputes.
- AI Agents: Assist with docs/triage/automation; work only via PRs; require maintainer review.

## Decisions
- Small/low‑risk → maintainer merges after review.
- Behavioral/API changes → discuss first (Discussion/Issue); lazy consensus (24–72h) before merge when feasible.
- Breaking changes → short RFC in Discussions; migration notes required in PR.
- Security → see [SECURITY.md](SECURITY.md) (private reporting only).

## Releases
- Branches → `canary` (integration) → `main` (stable).
- npm (when applicable) → `canary` → `@canary`, `main` → `latest`.

## Conduct
Participation follows the Contributor Covenant — see [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## Amendments
Propose changes to governance via PR.


## Supervised agent work

Claim a single writer for a shared checkout. Other participants inspect read-only. Preserve the
configured human Git identity and record the implementing tool, critic, tested revision and owner
decision separately. An agent cannot approve its own work or claim approval using the owner's login.
For supervised work, consensus informs design; the owner authorizes commits, pushes, merges and
deployments explicitly against their exact inputs. Repository contracts may narrow authority.
A passing check is evidence, never authorization.

Propose universal improvements only after a bounded trial, independent criticism and verification.
Keep failed trials in the originating repository. Obtain owner clearance for the exact public text.
Use synthetic examples; omit private links, identifiers, operational evidence and personal data.
