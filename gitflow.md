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
merge to canary for pre‑release; promote by merging to main.

