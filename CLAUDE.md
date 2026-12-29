# CLAUDE.md

Multi-language reusable GitHub Actions workflows library. No application code,
no toolchain (no package.json, no linter/test config) — just workflow files
and docs. Do not add one.

## Workflows

- `.github/workflows/pr-check-typescript.yml` — reusable PR checks for TypeScript/bun projects:
  `bun run lint`, `bun test`, `bun run typecheck` and `bun audit` as parallel jobs.
  Consumed via `uses: treilly94/gh-actions/.github/workflows/pr-check-typescript.yml@main`
- `.github/workflows/pr-check-python.yml` — reusable PR checks for Python projects:
  `uv run ruff check`, `uv run ruff format --check`, `uv run pytest` and `uv run mypy` as parallel jobs.
  Consumed via `uses: treilly94/gh-actions/.github/workflows/pr-check-python.yml@main`
- `.github/workflows/release-gh-pages.yml` — reusable release pipeline for bun:
  release-please, then deploys `dist/` to GitHub Pages.
  Consumed via `uses: treilly94/gh-actions/.github/workflows/release-gh-pages.yml@main`

Both are `on: workflow_call` only; they never run on this repo itself.
Both take an optional `directory` input (default `.`) so they work in
monorepos — commands run with `working-directory` set to it.
Additional language workflows (one file per language stack) will be added
alongside these.

## Conventions

- Consumers are bun projects: `bun install --frozen-lockfile`, `bun run lint`,
  `bun test`, `bun run build` → `dist/`.
- Keep workflows minimal — no extra steps beyond lint/test/typecheck/audit (PR) and
  checks/release-please/deploy (main).
- Git: work on a descriptive branch (e.g., `feat/short-description`) for new changes; open a PR to trigger branch-based CI checks. Once checks pass and the PR is approved, merge to `main` to trigger release and deploy pipelines.
- Git workflow: default branch `main`.

## Git workflow

- Default branch `main`.
- New work on a branch (`feat/<name>`, `fix/<name>`, `chore/<name>`).
- Open a PR; CI runs checks on the branch.
- Merge to `main` to trigger release-please + deploy.
- Commit messages: `Co-Authored-By: Claude Code <noreply@anthropic.com>`.
- PR descriptions: `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
