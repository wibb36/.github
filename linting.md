# linting

standard linter/formatter: biome

## why
- fast, single tool for format + lint
- consistent across repos

## install (node/js/ts)
```sh
npm i -D @biomejs/biome
# or
pnpm add -D @biomejs/biome
bun add -D @biomejs/biome
yarn add -D @biomejs/biome
```

## scripts (package.json)
```json
{
  "scripts": {
    "lint": "biome check .",
    "lint:fix": "biome check --apply .",
    "format": "biome format --write .",
    "format:check": "biome format --write=false ."
  }
}
```

## config (biome.json)
create `biome.json` at the repo root:
```json
{
  "formatter": { "enabled": true },
  "linter": { "enabled": true },
  "files": {
    "ignore": ["dist", "build", "coverage", "node_modules"]
  }
}
```

## ci usage (shared workflow)
in your repo, call the shared ci:
```yaml
name: ci
on:
  pull_request:
  push:
    branches: [canary, main]
jobs:
  use-shared:
    uses: wibb36/.github/.github/workflows/ci.yml@main
    with:
      install: npm ci
      lint: npx @biomejs/biome@latest check .
      test: npm test --ignore-scripts
```

non-js projects: override `install/lint/test` to your stack.

