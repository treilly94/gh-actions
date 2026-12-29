# CLAUDE.md

Multi-language reusable GitHub Actions workflows library. No application code,
no toolchain (no package.json, no linter/test config) — just workflow files
and docs. Do not add one.

All workflows are `on: workflow_call` only; they never run on this repo itself.
They take an optional `directory` input (default `.`) so they work in monorepos
— commands run with `working-directory` set to it.

## Workflows

| Workflow | File | Trigger (in consumer) | What it does |
|---|---|---|---|
| TypeScript PR Checks | `.github/workflows/pr-check-typescript.yml` | pull_request | `bun run lint`, `bun test`, `bun run typecheck`, `bun audit` — parallel jobs |
| Python PR Checks | `.github/workflows/pr-check-python.yml` | pull_request | `uv run ruff check`, `uv run ruff format --check`, `uv run pytest`, `uv run mypy` — parallel jobs |
| Release | `.github/workflows/release.yml` | push to `main` | release-please creates a GitHub release + tag from conventional commits; exposes `release_created` and `tag_name` outputs |
| Deploy GH Pages | `.github/workflows/deploy-gh-pages.yml` | push of tag `v*` | Checks out the released tag, builds `dist/`, deploys to GitHub Pages |
| Deploy Fly.io | `.github/workflows/deploy-fly.yml` | push of tag `v*` | Checks out the released tag, runs `flyctl deploy` to Fly.io |

Additional language workflows (one file per language stack) will be added
alongside these.

## How to add these workflows to a project

In the consuming repository, create thin wrapper workflow files under
`.github/workflows/` that call these reusable workflows. Example wrappers:

### PR checks (TypeScript/bun)

`.github/workflows/pr-checks.yml`
```yaml
name: PR Checks

on:
  pull_request:
    branches: [main]

jobs:
  checks:
    uses: treilly94/gh-actions/.github/workflows/pr-check-typescript.yml@main
    with:
      directory: . # optional: path to the TypeScript/bun project in a monorepo
```

### Release (push to main)

`.github/workflows/release.yml`
```yaml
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
      directory: . # optional: path to the project in a monorepo
```

### Deploy GH Pages (tag push)

`.github/workflows/deploy.yml`
```yaml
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

### Deploy Fly.io (tag push)

`.github/workflows/deploy.yml`
```yaml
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

### Required consumer setup

- Grant `contents: write` and `pull-requests: write` on the release workflow
  (release-please opens its own release PR).
- GitHub Pages: enable Pages with **Source: GitHub Actions**; grant
  `pages: write` and `id-token: write` on the GH Pages deploy workflow.
- Fly.io: commit a `fly.toml` to the project and add an `FLY_API_TOKEN`
  repository secret (create one with `fly tokens create deploy`); grant
  `contents: read` on the Fly.io deploy workflow.
- Enable the repo setting
  **Settings → Actions → General → Workflow permissions → Allow GitHub Actions to
  create and approve pull requests** (release-please opens its own PR).

## Conventions

- Consumers are bun projects: `bun install --frozen-lockfile`, `bun run lint`,
  `bun test`, `bun run build` → `dist/`.
- Keep workflows minimal — no extra steps beyond lint/test/typecheck/audit (PR) and
  release / deploy (main).
- Git: work on a descriptive branch (e.g., `feat/short-description`) for new changes; open a PR to trigger branch-based CI checks. Once checks pass and the PR is approved, merge to `main` to trigger release and deploy pipelines.

## Git workflow

- Default branch `main`.
- New work on a branch (`feat/<name>`, `fix/<name>`, `chore/<name>`).
- Open a PR; CI runs checks on the branch.
- Merge to `main` to trigger release-please + deploy.
- Commit messages: `Co-Authored-By: Claude Code <noreply@anthropic.com>`.
- PR descriptions: `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
