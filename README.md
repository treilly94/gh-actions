# gh-actions

Reusable GitHub Actions workflows, starting with bun and expanding to other
languages over time. First workflow extracted from the CI/CD pipeline in
[drum-app](https://github.com/treilly94/drum-app).

![License](https://img.shields.io/badge/license-GPL-3.0-blue.svg)
![GitHub](https://img.shields.io/badge/github-%23181717.svg?logo=github&logoColor=white)

## Workflows

| Workflow | File | Languages | What it does |
| --- | --- | --- | --- |
| TypeScript PR Checks | `.github/workflows/pr-check-typescript.yml` | TypeScript | Runs `bun run lint`, `bun test`, `bun run typecheck` and `bun audit` as four parallel jobs on every pull request |
| Python PR Checks | `.github/workflows/pr-check-python.yml` | Python | Runs `uv run ruff check`, `uv run ruff format --check`, `uv run pytest` and `uv run mypy` as four parallel jobs on every pull request |
| Release | `.github/workflows/release-gh-pages.yml` | bun | On `main`: release-please → deploy to GitHub Pages |

More language workflows will be added alongside these (one file per language stack).

## Usage

### PR checks — `pr-check-typescript.yml`

A reusable PR pipeline for TypeScript/bun projects that runs `bun run lint`, `bun test`, `bun run typecheck` and `bun audit` in parallel.
Consume from another repository with:

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks

on:
  pull_request:
    branches: [main]

jobs:
  checks:
    uses: treilly94/gh-actions/.github/workflows/pr-check-typescript.yml@main
    with:
      directory: . # optional: path to the TypeScript/bun project within a monorepo
```

### PR checks — `pr-check-python.yml`

A reusable PR pipeline for Python projects that runs `uv run ruff check`, `uv run ruff format --check`, `uv run pytest` and `uv run mypy` in parallel.
Consume from another repository with:

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks

on:
  pull_request:
    branches: [main]

jobs:
  checks:
    uses: treilly94/gh-actions/.github/workflows/pr-check-python.yml@main
    with:
      directory: . # optional: path to the Python project within a monorepo
```

### Release + deploy — `release-gh-pages.yml`

On push to `main`: release-please creates a GitHub release (from conventional
commits on `main`), then the released tag is deployed to GitHub Pages.

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write
  pages: write
  id-token: write

jobs:
  release:
    uses: treilly94/gh-actions/.github/workflows/release-gh-pages.yml@main
    with:
      directory: . # optional: path to the bun project within a monorepo
```

## Assumptions (bun workflows)

- The consuming project is a bun project with a committed lockfile
  (`bun install --frozen-lockfile` works in CI)
- The project provides a `lint` script (typically `bun run lint`) and test
  suite runnable with `bun test`
- The project builds with `bun run build` and publishes output to `dist/`
- GitHub Pages is enabled with **Source: GitHub Actions**
- The repository setting
  **Settings → Actions → General → Workflow permissions → Allow GitHub Actions to
  create and approve pull requests** is enabled (release-please opens its own PR)

## Licence

GPL-3.0 — see [LICENSE](LICENSE).
