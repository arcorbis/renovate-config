# renovate-config

Shared Renovate preset of the organization. A repository extends it in `renovate.json`:

```json
{ "extends": ["github>arcorbis/renovate-config"] }
```

| Rule | Value |
|---|---|
| Release age | 3 days; none for `arcorbis/actions` and for security fixes |
| Merge | never automatic |
| Groups | one per ecosystem |

The Renovate app needs access to this repository.
