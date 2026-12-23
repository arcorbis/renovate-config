# renovate-config

Shared Renovate preset of the organization. The whole `renovate.json` of a repository is:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>arcorbis/renovate-config"]
}
```

A repository adds a rule only for something no other repository has, for example an image it pins in its own file format. A rule that two repositories need goes into the preset.

| Rule | Value |
|---|---|
| Release age | 3 days; none for the tools of the organization and for security fixes |
| Merge | automatic for minor, patch, digest and lock file updates once every check passes; a major update waits for a person |
| Groups | `actions`, `tools`, `images`, `go modules`, `npm dependencies`, `python dependencies`, `hashicorp`, `arcorbis tools` |
| Commit and label | `chore(deps): …`, label `dependencies` |
| Terraform | a person merges every update of a provider or a module, because a merge can apply it |
| Claude plugins | `.claude/settings.json`, `CLAUDE.md`, `AGENTS.md` and `docs/*.md` follow the latest marketplace release of `arcorbis/claude-plugins` (`vX.Y.Z` tags; plugin tags `<plugin>-vX.Y.Z` are ignored) |
| HashiCorp | a person merges every `hashicorp/**` update, 7 days after its release at the earliest; one pull request holds them all, because the version of Terraform is written in several files |
| Images of the organization | `ghcr.io/arcorbis/**` follows the rule of the other tools: no delay, automatic merge except for a major update. A repository whose merge deploys the image sets `"automerge": false` for it |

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
  kind -- "Terraform, HashiCorp" --> person

  classDef sharedNode fill:#ECE8FD,stroke:#4B2BD6,color:#14233D
  classDef platformNode fill:#E3E8F1,stroke:#14233D,color:#14233D
  classDef positiveNode fill:#E2F2E6,stroke:#2E7D4F,color:#14233D
  classDef waitNode fill:#FFE9DB,stroke:#FF6B1A,color:#14233D
  class repository,preset sharedNode
  class renovate,pullRequest,kind platformNode
  class checks,merge positiveNode
  class person waitNode
```

## Versions outside a package file

| Written as | Files | Datasource |
|---|---|---|
| the pin of `arcorbis/claude-plugins`, or a link to one of its skills | `.claude/settings.json`; `CLAUDE.md`, `AGENTS.md`, `docs/*.md` | GitHub tags `vX.Y.Z` |
| `uvx <tool>==X.Y.Z` | workflows, `action.yml`, `*.sh` | PyPI |
| a version under `# renovate: datasource=<d> depName=<name> [versioning=<v>] [extractVersion=<re>]` | workflows, `action.yml`, `*.sh`, `Containerfile`, `Dockerfile` | the named one |
| `terraform-version: X.Y.Z`, the input of a shared action | workflows | GitHub releases |
| `<name>_image: <image>:<tag>@sha256:<digest>` | `defaults/main.yml` of an Ansible role | the registry of the image |

A version can come with the SHA-256 of a release file on the next line. The comment then names the datasource `github-release-attachments`, and the version is the exact tag of the release:

```sh
# renovate: datasource=github-release-attachments depName=actions/runner extractVersion=^(?<version>v.+)$
runner_version='v2.339.1'
runner_sha256='<64 hexadecimal digits>'
```

## Repository layout

| Path | Holds |
|---|---|
| `default.json` | The preset |
| `.github/workflows/ci.yml` | actionlint, zizmor and `renovate-config-validator --strict` |
| `.github/workflows/add-to-project.yml` | Adds a new issue to the Shared tooling project |
| `.github/workflows/move-to-review.yml` | Moves the issues a pull request closes to In review |
| `docs/workflow.md` | Overrides of the shared workflow |
