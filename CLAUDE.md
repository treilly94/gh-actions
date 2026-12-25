# CLAUDE.md

Pure-YAML library repo: reusable GitHub Actions workflows for bun projects. No
application code, no toolchain (no package.json, no Biome/Vitest config) — just
workflow files and docs. Do not add one.

## Workflows

- `.github/workflows/bun-pr.yml` — reusable PR checks (lint, unit tests,
  `bun audit`) as parallel jobs; consumed via `uses: treilly94/gh-actions/.github/workflows/bun-pr.yml@main`
- `.github/workflows/release.yml` — reusable release pipeline: calls bun-pr,
  then release-please, then deploys `dist/` to GitHub Pages

Both are `on: workflow_call` only; they never run on this repo itself.

## Conventions

- Consumers are bun projects: `bun install --frozen-lockfile`, `bun run lint`,
  `bun test`, `bun run build` → `dist/`.
- Keep workflows minimal — no extra steps beyond lint/test/audit (PR) and
  checks/release-please/deploy (main).
- Git: work on `main`. End commit messages with:
  `Co-Authored-By: Claude Code <noreply@anthropic.com>`

## Git workflow

- Default branch `main`.
