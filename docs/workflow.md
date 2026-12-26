# Workflow

Overrides of this repository. Every other value is the default of the `arcorbis-workflow` plugin (`docs/workflow-defaults.md` of `arcorbis/claude-plugins`), with the values of the kind `config`.

## Project

| Key | Value |
|---|---|
| Project URL | https://github.com/orgs/arcorbis/projects/3 |

## Repository

| Key | Value |
|---|---|
| Kind | `config` |

## Issue forms

| Key | Value |
|---|---|
| Forms directory | `.github/ISSUE_TEMPLATE/` of `arcorbis/.github` |

## Agents

| Key | Value |
|---|---|
| Gate command | `npx --package renovate -- renovate-config-validator --strict default.json` |

## Step delivery

| Key | Value |
|---|---|
| First branch | `git fetch origin && git checkout -b <branch> origin/main && gh stack init --base main <branch>` |
| Merge | the owner merges, or an agent with the owner's yes after every check ended. Every repository that extends the preset reads `main` at once |

## Release

| Key | Value |
|---|---|
| Release flow | none: repositories extend the preset from `main` |
