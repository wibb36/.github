## Outcome

Describe one change and its approved acceptance criteria. Enter `Refs #N` on its own line
with the actual issue number. Both v2 and revised v1 accept this reference. If the repository
pins an older v1, use `Fixes #N` only when closure is intended. Otherwise ask the maintainer
to review the non-closing reference.

## Review

- [ ] Implementation targets canary, or promotion comes from this repository's canary into main.
- [ ] Conventional title and commits, verified criteria and evidence are linked.
- [ ] For promotion, record the tested head, prior main, tree, staging result and rollback.

For exact-revision promotion, provide full SHAs on separate lines named `Prior-main:`,
`Staged-commit:` and `Staged-tree:`.
