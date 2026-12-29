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
| Release | `.github/workflows/release.yml` | bun/node | On `main`: release-please creates a GitHub release + tag from conventional commits |
| Deploy GH Pages | `.github/workflows/deploy-gh-pages.yml` | bun | Deploys `dist/` to GitHub Pages from a released tag |
| Deploy Fly.io | `.github/workflows/deploy-fly.yml` | any | Deploys a released tag to Fly.io (needs `FLY_API_TOKEN` secret) |

More language workflows will be added alongside these (one file per language stack).

## Adding to a project

All workflows are `on: workflow_call` only — they never run on this repo. In the
consuming repository, create thin wrapper workflow files under
`.github/workflows/` that call these reusable workflows:

```yaml
# Release wrapper (push to main)
jobs:
  release:
    uses: treilly94/gh-actions/.github/workflows/release.yml@main
    with:
      directory: . # optional: path to the project in a monorepo

# Deploy wrapper (tag push)
jobs:
  deploy:
    uses: treilly94/gh-actions/.github/workflows/deploy-gh-pages.yml@main
    with:
      tag: ${{ github.ref }}
      directory: .
```

See the Usage sections below for complete wrapper examples, required
permissions, and secrets for each pipeline.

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

### Release — `release.yml`

On push to `main`: release-please creates a GitHub release (from conventional
commits on `main`) and a tag. Exposes `release_created` and `tag_name` outputs
for a deploy pipeline to consume.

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

jobs:
  release:
    uses: treilly94/gh-actions/.github/workflows/release.yml@main
    with:
      directory: . # optional: path to the project within a monorepo
```

## Deploy GH Pages — `deploy-gh-pages.yml`

On a tag push: deploys the released tag's `dist/` to GitHub Pages. The tag push
itself is the signal that release-please already created a release on `main`, so
the deploy job checks the tag out directly — no need to re-run release-please.

```yaml
# .github/workflows/deploy.yml
name: Deploy GH Pages

on:
  push:
    tags: ['v*']
  workflow_dispatch:
    inputs:
      tag:
        description: 'Tag to deploy (manual runs only)'
        required: false
        type: string

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    uses: treilly94/gh-actions/.github/workflows/deploy-gh-pages.yml@main
    with:
      tag: ${{ github.event.inputs.tag || github.ref }}
      directory: .
```

## Deploy Fly.io — `deploy-fly.yml`

On a tag push: deploys the released tag to Fly.io using `flyctl deploy`.
Needs the `FLY_API_TOKEN` secret in the consuming repository
(create one with `fly tokens create deploy`).

```yaml
# .github/workflows/deploy.yml
name: Deploy Fly.io

on:
  push:
    tags: ['v*']
  workflow_dispatch:
    inputs:
      tag:
        description: 'Tag to deploy (manual runs only)'
        required: false
        type: string

permissions:
  contents: read

jobs:
  deploy:
    uses: treilly94/gh-actions/.github/workflows/deploy-fly.yml@main
    with:
      tag: ${{ github.event.inputs.tag || github.ref }}
      directory: .
```

A repo that wants both targets can have two thin deploy workflows (one for GH
Pages, one for Fly.io), each triggered by the same tag push.

## Assumptions

- The consuming project is a bun project with a committed lockfile
  (`bun install --frozen-lockfile` works in CI) — applies to the bun PR check
  and GH Pages deploy workflows.
- The project builds with `bun run build` and publishes output to `dist/`
  (GH Pages deploy only).
- GitHub Pages is enabled with **Source: GitHub Actions** (GH Pages deploy only).
- Fly.io deploy needs a `fly.toml` in the project and an `FLY_API_TOKEN`
  secret (create one with `fly tokens create deploy`) in the consuming repo.
- The repository setting
  **Settings → Actions → General → Workflow permissions → Allow GitHub Actions to
  create and approve pull requests** is enabled (release-please opens its own PR).

## Licence

GPL-3.0 — see [LICENSE](LICENSE).
