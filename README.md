# renovate-config

Shared Renovate preset of the organization. A repository extends it in `renovate.json`:

```json
{ "extends": ["github>arcorbis/renovate-config"] }
```

| Rule | Value |
|---|---|
| Release age | 3 days; none for `arcorbis/actions` and for security fixes |
| Merge | automatic for minor, patch, digest and lock file updates once every check passes; a major update waits for a person |
| Groups | one per ecosystem |
| Claude plugins | `.claude/settings.json`, `CLAUDE.md`, `AGENTS.md` and `docs/*.md` follow the latest marketplace release of `arcorbis/claude-plugins` (`vX.Y.Z` tags; plugin tags `<plugin>-vX.Y.Z` are ignored), merged without delay |
| HashiCorp | every `hashicorp/**` update held until HashiCorp confirms the rotation of its release keys, leaked on 2026-12-05 |

A repository whose checks are skipped (for example a job behind a disabled flag) shows them as passing on GitHub, so such a repository sets `"automerge": false` in its own `renovate.json` until its checks run.

The Renovate app needs access to this repository.

## How an update flows

```mermaid
flowchart LR
  repository["Repository<br/>renovate.json"] -- "extends" --> preset["default.json<br/>this preset"]
  preset -- "release age, groups,<br/>commit type" --> renovate(("Renovate app"))
  renovate -- "opens" --> pullRequest["Update pull request"]
  pullRequest --> kind{"Update type"}
  kind -- "minor, patch, digest,<br/>lock file" --> checks["Checks pass"] --> merge["Automatic merge"]
  kind -- "major" --> person["Waits for a person"]
  preset -. "HashiCorp held" .-> held["No pull request"]

  classDef sharedNode fill:#ECE8FD,stroke:#4B2BD6,color:#14233D
  classDef platformNode fill:#E3E8F1,stroke:#14233D,color:#14233D
  classDef positiveNode fill:#E2F2E6,stroke:#2E7D4F,color:#14233D
  classDef waitNode fill:#FFE9DB,stroke:#FF6B1A,color:#14233D
  class repository,preset sharedNode
  class renovate,pullRequest,kind platformNode
  class checks,merge positiveNode
  class person,held waitNode
```

| Source | Datasource | Rule |
|---|---|---|
| `arcorbis/actions` in workflows | GitHub tags | no release age, group `shared actions` |
| `arcorbis/claude-plugins` in `.claude/settings.json`, `CLAUDE.md`, `AGENTS.md`, `docs/*.md` | GitHub tags `vX.Y.Z` | no release age, commit type `build` |
| `uvx <tool>==X.Y.Z` in workflows and `action.yml` files | PyPI | group `actions` |
| `ENV` or `ARG` under `# renovate: datasource=<d> depName=<name> [versioning=<v>] [extractVersion=<re>]` in a `Containerfile` or `Dockerfile` | the named datasource | group `images`, commit type `build` |
| `NAME: value` key under `# renovate: datasource=<d> depName=<name> [versioning=<v>] [extractVersion=<re>]` in workflows and `action.yml` files | the named datasource | group `actions`, commit type `ci` |
| Every other dependency | its manager | 3 days of release age, one group per ecosystem |

## Repository layout

| Path | Holds |
|---|---|
| `default.json` | The preset |
| `.github/workflows/ci.yml` | actionlint, zizmor and `renovate-config-validator --strict` |
| `.github/workflows/add-to-project.yml` | Adds a new issue to the Shared tooling project |
| `.github/workflows/move-to-review.yml` | Moves the issues a pull request closes to In review |
| `docs/workflow.md` | Overrides of the shared workflow |
