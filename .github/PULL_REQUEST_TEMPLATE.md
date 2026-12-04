## Outcome

Describe one change and its approved acceptance criteria. Link the actual issue using this
repository's preflight version. For v2, enter `Refs #N` on its own line. For legacy v1, use
`Fixes #N` when closure is intended. Replace N with the actual number. If the issue must stay
open under v1, ask the maintainer to review the reference.

## Review

- [ ] Implementation targets canary, or promotion comes from this repository's canary into main.
- [ ] Conventional title and commits, verified criteria and evidence are linked.
- [ ] For promotion, record the tested head, prior main, tree, staging result and rollback.

For exact-revision promotion, provide full SHAs on separate lines named `Prior-main:`,
`Staged-commit:` and `Staged-tree:`.
