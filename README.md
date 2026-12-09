# OmbuLabs Skills

A Claude Code plugin marketplace for Rails upgrade tooling by [OmbuLabs.ai](https://www.ombulabs.ai), based on the [FastRuby.io](https://www.fastruby.io) methodology.

## Skills

| Skill | Description | Repo |
|-------|-------------|------|
| **dual-boot** | Dual-boot setup with `next_rails` gem for running two Rails/Ruby versions simultaneously | [claude-code_dual-boot-skill](https://github.com/ombulabs/claude-code_dual-boot-skill) |
| **rails-load-defaults** | Align `load_defaults` across Rails versions with safe, incremental config changes | [claude-code_rails-load-defaults-skill](https://github.com/ombulabs/claude-code_rails-load-defaults-skill) |
| **rails-upgrade** | Plan and execute Rails version upgrades following FastRuby.io methodology | [claude-code_rails-upgrade-skill](https://github.com/ombulabs/claude-code_rails-upgrade-skill) |
| **upgrade-cleanup** | Clean up after (or abandon) a Rails upgrade. Asks whether to keep the next or the current version, then drops `NextRails` branches and retires dual-boot scaffolding accordingly | [claude-code_rails-upgrade-skill](https://github.com/ombulabs/claude-code_rails-upgrade-skill) (sibling plugin) |

## Installation

**From inside the Claude Code CLI prompt (recommended):**

```
/plugin marketplace add ombulabs/claude-skills

/plugin install dual-boot@ombulabs-ai
/plugin install rails-load-defaults@ombulabs-ai
/plugin install rails-upgrade@ombulabs-ai
/plugin install upgrade-cleanup@ombulabs-ai
```

**From your terminal:**

```bash
# Add marketplace
claude plugin marketplace add https://github.com/ombulabs/claude-skills.git

# Install skills
claude plugin install dual-boot@ombulabs-ai
claude plugin install rails-load-defaults@ombulabs-ai
claude plugin install rails-upgrade@ombulabs-ai
claude plugin install upgrade-cleanup@ombulabs-ai
```

## Usage

After installation, skills are available as slash commands:

- `/rails-upgrade` - Run a full Rails upgrade
- `/dual-boot` - Set up dual-boot with next_rails
- `/rails-load-defaults` - Align load_defaults config
- `/upgrade-cleanup` - Finish or abandon an upgrade by removing dual-boot scaffolding (asks whether to keep the next or the current version)

## Dependency Chain

```
rails-upgrade
  ├── rails-load-defaults  (load_defaults alignment)
  ├── dual-boot            (dual-boot setup with next_rails)
  └── upgrade-cleanup      (post-upgrade cleanup, user-triggered)
```

All four skills should be installed together. The `rails-upgrade` skill references the others during a full upgrade workflow. `upgrade-cleanup` ships from the same repo as `rails-upgrade` (sibling plugin), but installs as its own entry.

## Releasing a Skill

Claude Code decides whether an installed plugin is stale from `version` in its `plugin.json`, so a change only reaches existing users when that version moves. Each skill repo releases with the shared action in this repo, and the marketplace follows the releases:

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

To use it in a skill repo, add `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: write

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0
      - uses: ombulabs/claude-skills/.github/actions/plugin-release@main
        with:
          manifest: .claude-plugin/plugin.json
          watch: my-skill/,.claude-plugin/
```

A repo with several plugins adds one step per plugin, each with its own `manifest`, `watch` and `tag-prefix`. The sync job expects `v` for a `url` source and `<last segment of path>-v` for a `git-subdir` source (for example `upgrade-cleanup-v0.2.0`). A plugin with no release yet keeps its current pin. A pin never moves to a commit that is not ahead of it: the sync leaves that plugin as it is and the run fails with a warning, as it does when the GitHub API errors for a plugin.

Both scripts take `--self-test`, which CI runs. `bin/sync-plugin-releases --dry-run` shows what the sync would change.

## License

MIT
