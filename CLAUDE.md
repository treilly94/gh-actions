# CLAUDE.md

Multi-language reusable GitHub Actions workflows library. No application code,
no toolchain (no package.json, no linter/test config) — just workflow files
and docs. Do not add one.

## Workflows

- `.github/workflows/bun-pr-checks.yml` — reusable PR checks for bun projects:
  `bun run lint`, `bun test` and `bun audit` as parallel jobs.
  Consumed via `uses: treilly94/gh-actions/.github/workflows/bun-pr-checks.yml@main`
- `.github/workflows/release.yml` — reusable release pipeline for bun:
  calls bun-pr-checks, then release-please, then deploys `dist/` to GitHub Pages.
  Consumed via `uses: treilly94/gh-actions/.github/workflows/release.yml@main`

Both are `on: workflow_call` only; they never run on this repo itself.
Both take an optional `directory` input (default `.`) so they work in
monorepos — commands run with `working-directory` set to it.
Additional language workflows (one file per language stack) will be added
alongside these.

## Conventions

- Consumers are bun projects: `bun install --frozen-lockfile`, `bun run lint`,
  `bun test`, `bun run build` → `dist/`.
- Keep workflows minimal — no extra steps beyond lint/test/audit (PR) and
  checks/release-please/deploy (main).
- Git: work on `main`. End commit messages with:
  `Co-Authored-By: Claude Code <noreply@anthropic.com>`

## Git workflow

- Default branch `main`.
