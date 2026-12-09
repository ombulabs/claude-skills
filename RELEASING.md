# Releasing

Claude Code decides whether an installed plugin is stale from `version` in its `plugin.json`, so a change only reaches existing users when that version moves. Each skill repo releases with the shared `plugin-release` action in this repo, and the marketplace follows the releases:

```
skill repo PR      bump plugin.json version
      │            (plugin-release fails the PR if skill files changed without a bump)
      ▼
merge to main      plugin-release tags vX.Y.Z and creates the GitHub release
      │
      ▼
this repo          sync-plugin-releases (weekdays at noon New York time, or by
                   hand) pins the entry to ref: vX.Y.Z + the tag's sha
      │
      ▼
users              /plugin marketplace update ombulabs-ai
```

Which bump to pick for a change is up to each skill, in its own `RELEASING.md`.

## Using the action in a skill repo

The skill repo's `.github/workflows/release.yml` runs on pull requests and on pushes to `main`. It checks out the repo with `fetch-depth: 0` (the check needs the tags) and calls `ombulabs/claude-skills/.github/actions/plugin-release@main` with:

- `manifest`: path to the plugin's `plugin.json`
- `watch`: comma-separated paths whose changes need a bump, usually the skill folder and `.claude-plugin/`
- `tag-prefix`: `v` by default

A repo with several plugins calls the action once per plugin, each with its own `manifest`, `watch` and `tag-prefix`.

## How the sync pins plugins

- The tag prefix is `v` for a `url` source, and the last segment of the path plus `-v` for a `git-subdir` source (for example `upgrade-cleanup-v0.2.0`).
- Only published GitHub releases count, not bare tags, drafts or pre-releases.
- A plugin with no release yet keeps its current pin.
- A pin never moves to a commit that is not ahead of it. The sync leaves that plugin as it is and the run fails with a warning, as it does when the GitHub API errors for a plugin.

## Scripts

Both scripts take `--self-test`, which CI runs. `bin/sync-plugin-releases --dry-run` shows what the sync would change.
