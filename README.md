# OmbuLabs Skills

A Claude Code plugin marketplace for Rails and Ruby upgrade tooling by [OmbuLabs.ai](https://www.ombulabs.ai), based on the [FastRuby.io](https://www.fastruby.io) methodology.

## Skills

| Skill | Description | Repo |
|-------|-------------|------|
| **dual-boot** | Dual-boot setup with `next_rails` gem for running two Rails/Ruby versions simultaneously | [claude-code_dual-boot-skill](https://github.com/ombulabs/claude-code_dual-boot-skill) |
| **rails-load-defaults** | Align `load_defaults` across Rails versions with safe, incremental config changes | [claude-code_rails-load-defaults-skill](https://github.com/ombulabs/claude-code_rails-load-defaults-skill) |
| **rails-upgrade** | Plan and execute Rails version upgrades following FastRuby.io methodology | [claude-code_rails-upgrade-skill](https://github.com/ombulabs/claude-code_rails-upgrade-skill) |
| **ruby-upgrade** | Plan and execute Ruby version upgrades one minor version at a time, following FastRuby.io methodology | [claude-code_ruby-upgrade-skill](https://github.com/ombulabs/claude-code_ruby-upgrade-skill) |
| **upgrade-cleanup** | Clean up after (or abandon) a Rails upgrade. Asks whether to keep the next or the current version, then drops `NextRails` branches and retires dual-boot scaffolding accordingly | [claude-code_rails-upgrade-skill](https://github.com/ombulabs/claude-code_rails-upgrade-skill) (sibling plugin) |

## Installation

**From inside the Claude Code CLI prompt (recommended):**

```
/plugin marketplace add ombulabs/claude-skills

/plugin install dual-boot@ombulabs-ai
/plugin install rails-load-defaults@ombulabs-ai
/plugin install rails-upgrade@ombulabs-ai
/plugin install ruby-upgrade@ombulabs-ai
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
claude plugin install ruby-upgrade@ombulabs-ai
claude plugin install upgrade-cleanup@ombulabs-ai
```

## Usage

After installation, skills are available as slash commands:

- `/rails-upgrade` - Run a full Rails upgrade
- `/dual-boot` - Set up dual-boot with next_rails
- `/rails-load-defaults` - Align load_defaults config
- `/ruby-upgrade` - Upgrade the app's Ruby version, one minor at a time
- `/upgrade-cleanup` - Finish or abandon an upgrade by removing dual-boot scaffolding (asks whether to keep the next or the current version)

## Dependency Chain

```
rails-upgrade
  ├── rails-load-defaults  (load_defaults alignment)
  ├── dual-boot            (dual-boot setup with next_rails)
  └── upgrade-cleanup      (post-upgrade cleanup, user-triggered)
```

All four skills should be installed together. The `rails-upgrade` skill references the others during a full upgrade workflow. `upgrade-cleanup` ships from the same repo as `rails-upgrade` (sibling plugin), but installs as its own entry.

`ruby-upgrade` stands on its own and is not part of this chain. Use it alongside `rails-upgrade` when an app needs both, landing each Ruby hop and each Rails hop as its own change.

## Releasing a Skill

Skill repos release by bumping their `plugin.json` version; the marketplace follows their GitHub releases. See [RELEASING.md](RELEASING.md).

## License

MIT
