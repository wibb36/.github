# Linting

Use Biome for JavaScript and TypeScript when the repository adopts it. Install an exact version
with the repository’s package manager, commit its lockfile, and run the local binary via scripts.

| Script | Biome 2 command |
| --- | --- |
| lint | `biome check .` |
| format | `biome format --write .` |
| format:check | `biome format .` |

Use the schema for the installed version. Respect the repository's EditorConfig and exclude
vendored and generated code. CI should use a frozen install and the same read-only scripts.
When calling the shared CI workflow, pin its reviewed revision and override the default install,
lint, test and typecheck commands for the caller's toolchain. Provision that toolchain first;
use a local caller job if the reusable job does not provide it.
