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
