# Repository rules

## Git

- Identity: an agent commits as `timothee-auffret-agent <334377294+timothee-auffret-agent@users.noreply.github.com>`; the owner commits as `Timothée Auffret <98650963+timothee-auffret@users.noreply.github.com>`. Author equals committer. An agent checks `git config --get user.email` before its first commit.
- Every agent commit ends with the trailer `Co-authored-by: Timothée Auffret <98650963+timothee-auffret@users.noreply.github.com>`.
- Conventional Commits in English: `type(scope): subject`, imperative, lower case, no final period. The body states what was wrong, then what changed; it is written to a file and passed with `-F`.
- Changes reach `main` by squash of an approved pull request with a green `ci`; the owner merges, or an agent with their yes. There is no release: every repository that extends the preset reads `main`.
- No test files: this repository holds configuration as code. A script is tried by hand, and the trial stays outside the repository.

## Prose

Short, plain declarative sentences. No narration, no metaphor, no first or second person, no history.

## Secrets

- The repository is public. No secret, token, key, host name or address in it.

## Preset

- A rule that two repositories need goes into `default.json`. A rule for one repository stays in its `renovate.json`.
- In `packageRules` the last match wins: a rule that stops an automatic merge stays after the rule that allows it.
- `README.md` states each rule of the preset. A change of a rule changes it too.
