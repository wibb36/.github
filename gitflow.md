# git flow

simple, optional‑friendly workflow for all repos.

## scope (optional, but recommended)
before add → define goal, context, acceptance.

## plan
discussion → issue → pr → merge → release.

## branches
pr base → canary (integration) → main (stable).
npm (when applicable) → canary → @canary, main → latest.

## commits
conventional commits; reference the issue (e.g., fixes #123).

## quality
before commit → format/lint.
before push → tests/typecheck.
after push → ci runs; keep green.

## ship
Review implementation PRs into canary. Stage the final canary commit, including version changes.
Record the tested commit, tree, previous main and evidence in the promotion PR. Re-read both
remote refs before promotion. If either changed, stop for review. When main is an ancestor of
the candidate, the authorized owner may fast-forward main to exactly that commit and verify
the remote commit and tree. A new merge, rebase or squash commit requires fresh evidence.
A branch promotion does not authorize publishing or deployment.

