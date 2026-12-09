# Releasing

Claude Code decides whether an installed plugin is stale from `version` in its `plugin.json`, so a change only reaches existing users when that version moves. Each skill repo releases with the shared `plugin-release` action in this repo, and the marketplace follows the releases:

```
skill repo PR      bump plugin.json version
      │            (plugin-release fails the PR if skill files changed without a bump)
      ▼
merge to main      plugin-release tags vX.Y.Z and creates the GitHub release
      │
      ▼
this repo          sync-plugin-releases (weekdays at noon Philadelphia time, or by
                   hand) pins the entry to ref: vX.Y.Z + the tag's sha
      │
      ▼
users              /plugin marketplace update ombulabs-ai
```

This file is the single source for how every skill in the marketplace releases.

## Which bump

A skill has no API, so its contract is how it is invoked and what it tells the agent to do.

| Bump | Meaning | Examples |
|------|---------|----------|
| MAJOR | Breaking change to how the skill is invoked or structured | renaming the skill, reshaping its workflow sequence so an earlier plan no longer applies |
| MINOR | New coverage or capability | support for a new Rails or Ruby version, a new workflow, script or template |
| PATCH | Corrections and wording | a fixed guide entry or config default, a new gotcha, a clarified step |

A correction is a PATCH even when it changes what the skill writes into an app (a fixed config default, a corrected fix snippet): it moves the output toward what Rails or Ruby actually does, and it does not change how the skill is used.

While a version is `0.x`, breaking changes go in a MINOR bump. Changes outside the watched paths (README, evals, CI, repo docs) need no bump and release nothing.

Skill repos keep no `CHANGELOG.md`. Release notes are generated from the PRs merged since the last release, so write PR titles for the reader, and put the reasoning behind each change in its commit body.

## Using the action in a skill repo

The skill repo's `.github/workflows/release.yml` has a `check` job for pull requests, with a read-only token, and a `release` job for pushes to `main`, the only one with `contents: write`. Both check out the repo with `fetch-depth: 0` (the check needs the tags) and call `ombulabs/claude-skills/.github/actions/plugin-release@main`. The `release` job also sets `concurrency: { group: release-main, cancel-in-progress: false }`, so each push checks against the tag the previous push created instead of two runs racing to create the same release. The action is used from `@main` on purpose: it is shared policy, so a fix here reaches every skill repo at once. Its inputs:

- `manifest`: path to the plugin's `plugin.json`
- `watch`: comma-separated paths whose changes need a bump, usually the skill folder and `.claude-plugin/`
- `tag-prefix`: `v` by default

A repo with several plugins calls the action once per plugin, each with its own `manifest`, `watch` and `tag-prefix`, and gives every call after the first `if: ${{ !cancelled() }}` so one plugin's failure does not skip the next one's check or release. Those calls also run when checkout itself failed; the first error in the log is then the real one.

## How the sync pins plugins

- The tag prefix is `v` for a `url` source, and the last segment of the path plus `-v` for a `git-subdir` source (for example `upgrade-cleanup-v0.2.0`).
- Only published GitHub releases count, not bare tags, drafts or pre-releases.
- A plugin with no release yet keeps its current pin.
- A pin never moves to a commit that is not ahead of it. The sync leaves that plugin as it is and the run fails with a warning, as it does when the GitHub API errors for a plugin.

## Checking a release shipped

After the sync job has run, in a scratch directory:

```
/plugin marketplace update ombulabs-ai
/plugin install <plugin>@ombulabs-ai
```

The installed version should match the tag. A previous version means the cache did not invalidate, which almost always means the bump was missed.

Do not also set `version` in a marketplace entry: `plugin.json` wins, so a second version there only misleads.

## Scripts

Both scripts take `--self-test`, which CI runs. `bin/sync-plugin-releases --dry-run` shows what the sync would change.
