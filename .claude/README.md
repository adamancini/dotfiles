# Claude Code Configuration Management

This document explains what Claude Code files are synced via yadm and why.

## Tracked Files (Synced Across Machines)

### Core Configuration
- **`.claude/CLAUDE.md`** - Personal Claude Code configuration and preferences

### Custom Agents & Skills

**Note:** All custom agents and skills are now managed in the `devops-toolkit` plugin repository (no longer stored in `.claude/agents/` or `.claude/skills/`). This allows agents and skills to be synced via git and shared across workstations through the plugin system.

See the "Plugin Repositories" section below for the devops-toolkit repository location and complete list of agents and skills.

### Hooks
- **`.claude/hooks/user-prompt-submit-mcp-reminder.py`** - Reminds about MCP security validation
- **`.claude/hooks/block-cd-git-compound.py`** - PreToolUse hook that blocks `cd <path> && git ...` (use `git -C <path>` instead)
- **`.claude/hooks/track-worktree.sh`** - Worktree tracking helper

Hooks are wired in `~/.claude/settings.json` under `hooks.PreToolUse` (and other event arrays). Add new enforcement there, not via the `hookify` plugin — see note below.

### codebase-memory-mcp (code knowledge graph)

Installed and wired by bootstrap phase `~/.config/yadm/bootstrap.d/65-codebase-memory.sh`,
not by the upstream `codebase-memory-mcp install` (which also edits `~/.zshrc`, VS Code and `~/.copilot`).

- **Binary:** Homebrew formula `adamancini/tap/codebase-memory-mcp` ([adamancini/homebrew-tap](https://github.com/adamancini/homebrew-tap)), pinned version + sha256, listed in the Brewfile
- **MCP:** user-scope server `codebase-memory-mcp` -> `$(brew --prefix)/opt/codebase-memory-mcp/bin/codebase-memory-mcp`
- **Hooks** (merged into untracked `settings.json` by the script): SessionStart, SubagentStart, PreToolUse `Grep|Glob|Bash`, all calling `codebase-memory-mcp hook-augment`. No PostToolUse Read hook, by choice. Augmentation needs the daemon, which the first MCP session starts on demand
- **Agents + skill:** `~/.claude/agents/codebase-memory*.md` and `~/.claude/skills/codebase-memory/` are generated from the installed binary and are NOT tracked in yadm (excluded via the yadm repo's `info/exclude`)
- **Graph UI:** disabled (`ui_enabled=false`)

Upgrade: bump the formula in the tap, then `brew upgrade codebase-memory-mcp && ~/.config/yadm/bootstrap.d/65-codebase-memory.sh`.
Verify: `~/.config/yadm/bootstrap.d/65-codebase-memory.sh --check`.

### mcp-lazy (lazy start for credentialed MCP servers)

- **Script:** `~/.local/bin/mcp-lazy` (tracked in yadm). Usage: `mcp-lazy -- <real server command...>`
- **Why:** Claude Code starts every stdio MCP server at session start. Servers wrapped in `pass-exec` would pop the pass-broker dialog on every session. mcp-lazy answers discovery (`server/discover`, `initialize`, `tools/list`, `resources/list`, `subscriptions/listen`) from a cache and spawns the real server on the first tool call.
- **In use by:** user-scope `grafana` server (`~/.claude.json`, not tracked): `mcp-lazy -- pass-exec -r ... -- env GRAFANA_URL=... uvx mcp-grafana@<ver> --disable-write`
- **Cache:** `~/.cache/mcp-lazy/<sha of argv>.json`, keyed by protocol version + method. Changing the wrapped command or a Claude Code protocol bump costs one prompt at the next session start, which refills the cache
- **Debug:** `MCP_LAZY_TRACE=/path/to/file` logs every message

#### Setting up grafana MCP on a new machine

yadm brings the script, but the server entry lives in `~/.claude.json`, which is not tracked. Do this once per machine.

1. **Prerequisites**
   - `yadm pull` has run, so `~/.local/bin/mcp-lazy` exists and is executable (`ls -l ~/.local/bin/mcp-lazy`)
   - `python3` (stdlib only) and `uvx` (Homebrew `uv`) are on PATH
   - pass-broker is running (bootstrap `45-pass-broker.sh`) and `~/.config/pass-broker/allowlist` contains `fleet-infra/`
   - The pass entry exists: `ls ~/.password-store/fleet-infra/grafana.annarchy.net/` shows `grafana-mcp-token.gpg`
2. **Add the server** (user scope). The JSON is built from `$HOME`, so the same command works on macOS (`/Users/ada`) and Linux (`/home/ada`):

   ```zsh
   claude mcp add-json -s user grafana "$(jq -nc --arg lazy "$HOME/.local/bin/mcp-lazy" '{
     type: "stdio", command: $lazy, env: {},
     args: ["--", "pass-exec", "-r", "Grafana MCP read-only token for Claude Code",
            "--env", "GRAFANA_SERVICE_ACCOUNT_TOKEN=fleet-infra/grafana.annarchy.net/grafana-mcp-token",
            "--", "env", "GRAFANA_URL=https://grafana.annarchy.net",
            "uvx", "mcp-grafana@2.2.0", "--disable-write"]}')"
   ```

   If an entry already exists, run `claude mcp remove grafana -s user` first.
3. **Fill the cache.** Start one Claude session and approve the pass-broker dialog once. The cache in `~/.cache/mcp-lazy/` is written then, and later sessions start without a prompt. The cache is per machine and is not tracked.
4. **Verify**
   - `claude mcp get grafana` shows `Status: ✔ Connected`
   - Run it again and compare `wc -l < ~/.local/state/pass-broker/audit.log` before and after: it must not grow
   - In a session, ask for something that calls a grafana tool (for example "list grafana datasources"). That call, and only that call, triggers the dialog

#### Upgrading mcp-grafana

Bump the version in the `args` (`claude mcp remove grafana -s user`, then step 2 with the new version). The cache is keyed by a hash of the full command, so the next session start misses the cache and shows one dialog, which refills it. Old cache files can be deleted: `setopt null_glob; rm -- ~/.cache/mcp-lazy/*.json`.

#### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Dialog at every session start again | The cache misses. Trace a health check: `MCP_LAZY_TRACE=/tmp/mcp-lazy.log claude mcp get grafana; cat /tmp/mcp-lazy.log`. A `starting real server` line right after a `recv` shows which request missed. Usual causes: (a) the command in `~/.claude.json` changed (new hash; one approval refills it); (b) Claude Code moved to a new MCP protocol version (cache keys are `<version>\|<method>`; one approval refills it); (c) Claude Code started sending a new discovery method at startup. For (c), add the method to `CACHEABLE` (if the server answers it) or `LOCAL_EMPTY` (if `{}` is a valid answer) in `mcp-lazy` |
| A dialog appears but the session keeps prompting | The cache file cannot be written. Check that `~/.cache/mcp-lazy/` exists and is writable |
| Tool call fails with `mcp-lazy: real server failed to start (auth denied?)` | The dialog was denied or timed out, or `pass-exec` failed. Check the last line of `~/.local/state/pass-broker/audit.log`. The next tool call asks again |
| Tool call fails with `real server exited (N)` | The real server crashed. Run the wrapped command by hand to see its stderr: `pass-exec -r test --env GRAFANA_SERVICE_ACCOUNT_TOKEN=fleet-infra/grafana.annarchy.net/grafana-mcp-token -- env GRAFANA_URL=https://grafana.annarchy.net uvx mcp-grafana@2.2.0 --disable-write` (Ctrl-C after it logs `Starting Grafana MCP server`) |
| grafana shows `✘ Failed` in `/mcp` | `mcp-lazy` itself did not start: check the `command` path in `~/.claude.json` (`jq '.mcpServers.grafana' ~/.claude.json`), that the file is executable, and that `python3` is on PATH |
| Tools are missing or outdated after an upgrade | The tool list comes from the cache. Delete the cache file (see Upgrading) and start a session |

**Rollback:** to stop using mcp-lazy, re-add the server with `"command": "pass-exec"` and the args after `"--"` (drop the leading `"--"`). Claude then starts grafana at every session start again, with a dialog each time.

### Hookify Rules — NOT USED at user scope

The `hookify` plugin loads rules from `.claude/hookify.*.local.md` **relative to the hook's CWD**, which is the project root when Claude Code runs. User-level rules at `~/.claude/hookify.*.local.md` therefore only fire when CWD happens to be `~`, which is almost never. All previously-tracked user-level hookify rules have been removed. Use native Claude Code hooks in `~/.claude/settings.json` for global enforcement; reserve hookify for per-project rules placed at `<project>/.claude/hookify.*.local.md`.

### Plugin Configuration
- **`.claude/plugins/config.json`** - Plugin system configuration
- **`.claude/plugins/known_marketplaces.json`** - Registered plugin marketplaces

### Scripts
- **`.claude/statusline-command.sh`** - Custom statusline showing git, k8s, system info

## NOT Tracked (Local-Only)

### Cache and Temporary Files
- `.claude/plugins/cache/` - Downloaded plugin cache (regenerated from marketplaces; tracking causes merge conflicts)
- `.claude/plugins/installed_plugins.json` - Plugin install registry (regenerated; has timestamps/paths that churn across workstations)
- `.claude/plugins/marketplaces/` - Marketplace repositories (cloned from remote; tracking causes merge conflicts)
- `.claude/file-history/` - File edit history (session-specific)
- `.claude/debug/` - Debug logs (temporary)
- `.claude/ide/*.lock` - IDE lock files (process-specific)

### Project-Specific Data
- `.claude/projects/` - Per-project conversation history (machine-specific paths)
- `.claude/todos/` - Todo list state (session-specific)
- `.claude/shell-snapshots/` - Shell environment snapshots (machine-specific)
- `.claude/history.jsonl` - Command history (local)

### Security State
- `.claude/security_warnings_state_*.json` - Security warning tracking (session-specific)

### Corrupted Files
- `.claude.json.corrupted.*` - Backup corruption records (not needed on other machines)

## Plugin Repositories

Plugin repositories like `.claude/plugins/repos/devops-toolkit/` are **separate git repositories**
used for editing and pushing agent/skill changes. They are NOT what Claude Code actually loads --
the active plugin installs through the marketplace flow and runs from the plugin cache:

```bash
# Register the marketplace and install the plugin (what's actually loaded at runtime)
claude plugin marketplace add adamancini/devops-toolkit
claude plugin install devops-toolkit@devops-toolkit --scope user

# Separately, clone the dev copy for editing agents/skills
cd ~/.claude/plugins/repos
git clone git@github.com:adamancini/devops-toolkit.git
```

## Current Plugin Configuration

### Plugin Architecture

**All plugins are installed at USER SCOPE** (globally available on each workstation).

**Installation Strategy:**
- Plugins installed at **user scope** via `claude plugin install PLUGIN@MARKETPLACE --scope user`
- Available globally across all projects on a workstation
- Each workstation can have different plugins enabled

**Known Pitfalls:**
- **NEVER install plugins at local scope** — they won't be visible from other directories. Always use `--scope user`.
- **devops-toolkit requires the marketplace flow, not a local-path install** — `claude plugin install /path/to/devops-toolkit` does not reflect how it actually runs. Use `claude plugin marketplace add adamancini/devops-toolkit` then `claude plugin install devops-toolkit@devops-toolkit --scope user`. The `plugins/repos/devops-toolkit` clone is only for editing/pushing changes.
- **NEVER use `settings.local.json` at any scope** — at project scope it shadows (fully replaces) the user-level `settings.json`, breaking `enabledPlugins`, `permissions.allow`, and hooks in all subdirectories. Use `settings.json` only.
- **NEVER track plugin state in yadm** — `installed_plugins.json`, `plugins/cache/`, and `plugins/marketplaces/` cause constant merge conflicts from cache churn. Use the bootstrap script to reinstall on new machines.

### Installed Marketplaces
- **superpowers-marketplace** (obra/superpowers-marketplace)
- **claude-plugins-official** (anthropics/claude-plugins-official)
- **claude-code-workflows** (wshobson/agents)
- **yamlscript** (yaml/yamlscript)
- **i-have-adhd** (ayghri/i-have-adhd)
- **devops-toolkit** (adamancini/devops-toolkit) - GitHub-sourced marketplace; installs via the cache like any other marketplace plugin (see "devops-toolkit Plugin Sync" below for the separate dev clone at `plugins/repos/devops-toolkit`)

### Plugins Available

All plugins are available but selectively enabled. Enable them per-project as needed.

**From claude-plugins-official:**
- pr-review-toolkit, commit-commands, feature-dev, code-review
- security-guidance, context7, frontend-design, gopls-lsp
- plugin-dev, Notion, explanatory-output-style, learning-output-style

**From superpowers-marketplace:**
- elements-of-style

**From i-have-adhd:**
- i-have-adhd (user scope, enabled). ADHD-friendly output shaping. Off until you run `/i-have-adhd`; "stop adhd mode" turns it off. For always-on, `touch ~/.claude/.i-have-adhd-always` (a SessionStart hook then injects the rules).

**From claude-code-workflows:**
- cicd-automation, cloud-infrastructure, code-documentation
- code-refactoring, codebase-cleanup, developer-essentials
- distributed-debugging, documentation-generation
- error-debugging, error-diagnostics, kubernetes-operations
- shell-scripting, agent-orchestration, context-management
- debugging-toolkit, full-stack-orchestration, git-pr-workflows
- observability-monitoring, security-compliance, security-scanning
- systems-programming, unit-testing

### Per-Project Plugin Enablement

Create `.claude/settings.json` in any project to enable additional plugins:

```json
{
  "enabledPlugins": {
    "kubernetes-operations@claude-code-workflows": true,
    "shell-scripting@claude-code-workflows": true,
    "pr-review-toolkit@claude-plugins-official": true
  }
}
```

**Project Templates Available:**
- Kubernetes/Helm: `~/.claude/templates/kubernetes-settings.json`
- Go Development: `~/.claude/templates/go-settings.json`
- Shell Scripting: `~/.claude/templates/shell-settings.json`
- DevOps/Infrastructure: `~/.claude/templates/devops-settings.json`

## Setup on New Machine

When setting up a new machine with yadm:

1. **Clone dotfiles:**
   ```bash
   yadm clone https://github.com/adamancini/dotfiles.git
   ```

2. **Install Claude Code:**
   Follow Claude Code installation instructions

3. **Update and install plugin marketplaces:**
   ```bash
   claude plugin marketplace update
   ```

4. **Install all plugins at USER SCOPE:**
   ```bash
   # Core plugins
   claude plugin install superpowers@superpowers-marketplace --scope user
   claude plugin install episodic-memory@superpowers-marketplace --scope user
   claude plugin install superpowers-developing-for-claude-code@superpowers-marketplace --scope user
   claude plugin install hookify@claude-plugins-official --scope user

   # Additional plugins (enable per-project as needed)
   claude plugin install elements-of-style@superpowers-marketplace --scope user
   claude plugin install pr-review-toolkit@claude-plugins-official --scope user
   claude plugin install feature-dev@claude-plugins-official --scope user
   claude plugin install commit-commands@claude-plugins-official --scope user
   claude plugin install kubernetes-operations@claude-code-workflows --scope user
   claude plugin install shell-scripting@claude-code-workflows --scope user
   # ... (install others as needed)
   ```

5. **Install devops-toolkit (agents and skills):**
   ```bash
   # devops-toolkit installs through the marketplace flow, not a local path install
   claude plugin marketplace add adamancini/devops-toolkit
   claude plugin install devops-toolkit@devops-toolkit --scope user

   # Separately, clone the dev copy used for editing/pushing agent and skill changes
   cd ~/.claude/plugins/repos
   git clone git@github.com:adamancini/devops-toolkit.git
   ```

6. **Verify configuration:**
   ```bash
   claude plugin list | grep "Scope: user"  # All plugins at user scope
   claude plugin list | grep "enabled"      # See which are enabled
   ls ~/.claude/templates/                  # Project templates
   ls ~/.claude/hooks/                      # Custom Claude Code hooks
   jq '.hooks | keys' ~/.claude/settings.json  # Wired hook events
   ```

## Rationale

### Why Track These Files?
- **Custom agents** - Now managed via devops-toolkit plugin repository (separate git repo)
- **Hooks** - `.claude/hooks/` scripts and wiring in `settings.json` enforce consistency across all machines
- **Custom skills** - Domain-specific knowledge and automation (non-plugin skills)
- **Plugin config** - Which plugins/marketplaces to use

### Why NOT Track These Files?
- **Cache** - Regenerated automatically, wastes space
- **installed_plugins.json** - Contains timestamps/paths that change frequently, regenerated on install
- **Project history** - Machine-specific paths, privacy concerns
- **Debug logs** - Temporary, large, not useful across machines
- **Session state** - Only relevant to active sessions
- **Plugin repos** - Separate git repositories (avoid nested repos)

## Maintenance

### Adding New Trackable Files
```bash
yadm add ~/.claude/your-new-file.md
yadm commit -m "Add new Claude Code configuration"
yadm push
```

### Updating on Other Machines
```bash
yadm pull
# Verify changes
yadm status
```

### Checking What's Tracked
```bash
yadm ls-files | grep "^\.claude"
```

## Best Practices

1. **Custom agents** - Manage via plugin repositories (like devops-toolkit) for better organization and git sync
2. **Custom skills** - Track standalone skills in `.claude/skills/`, or add to plugin repos for shared workflows
3. **Hooks** - Track `.claude/hooks/` scripts and `.claude/settings.json` hook wiring to maintain consistency across machines. Avoid user-level hookify rules — they don't fire (see Hookify section above).
4. **Plugin repos** - Manage as separate git repositories (agents and skills live here)
5. **Marketplaces** - Don't track (they're cloned from upstream)
6. **Cache** - Never track (regenerated automatically)
7. **Secrets** - Never track (use `.local.md` files ignored by yadm)

## Bootstrap System

The laptop bootstrap system automates the setup of a fresh machine with all essential tools and configurations. The system is modular, idempotent, and can be run multiple times safely.

### Architecture

The bootstrap system uses a modular phase-based approach:

```
~/.config/yadm/
  ├── bootstrap                    # Main orchestrator (runs automatically after yadm clone)
  └── bootstrap.d/                 # Modular phase scripts
      ├── 00-prerequisites.sh      # Verify prerequisites (GPG key, internet, etc.)
      ├── 10-core-tools.sh         # Install Homebrew and essential tools
      ├── 20-shell-config.sh       # Setup shell environment and YADM templates
      ├── 30-ssh-keys.sh           # Interactive SSH key setup
      ├── 40-gpg-passstore.sh      # Configure GPG and password-store
      ├── 50-brewfile.sh           # Install packages from Brewfile
      ├── 60-claude-plugins.sh     # Setup Claude Code plugins
      └── 90-finalize.sh           # Health checks and final report

~/bin/
  └── bootstrap-laptop.sh          # Convenient wrapper for manual invocation
```

### Prerequisites

Before running bootstrap, ensure:

1. **GPG Key Restored**
   - Your GPG private key must be imported: `gpg --import /path/to/key.asc`
   - Trust the key: `gpg --edit-key adab3ta@gmail.com` → `trust` → `5` → `quit`

2. **Internet Connection**
   - Required for downloading tools and cloning repositories

3. **macOS (or Linux experimental)**
   - Currently optimized for macOS, Linux support is experimental

### Usage

#### Automatic Bootstrap (Recommended)

When you clone your dotfiles with YADM, bootstrap runs automatically:

```bash
# Clone dotfiles (bootstrap runs automatically)
yadm clone git@github.com:adamancini/dotfiles.git
```

#### Manual Bootstrap

```bash
# Run full bootstrap
~/.config/yadm/bootstrap

# Or use the convenient wrapper
~/bin/bootstrap-laptop.sh
```

#### Selective Phase Execution

```bash
# Skip specific phases (e.g., SSH and GPG if already configured)
SKIP_PHASES="30,40" ~/.config/yadm/bootstrap

# Run only specific phases
ONLY_PHASES="50,60" ~/.config/yadm/bootstrap   # Only Brewfile and Claude plugins

# Verbose debug output
DEBUG=1 ~/.config/yadm/bootstrap
```

### Phase Details

**00-prerequisites:** Verifies GPG key presence, internet connectivity, sudo access, OS compatibility

**10-core-tools:** Installs Xcode CLI tools, Homebrew, git, gnupg, yadm, pass

**20-shell-config:** Runs `yadm alt` to create template symlinks, verifies shell configuration

**30-ssh-keys:** Interactive prompt to generate new SSH keys or import existing ones, creates symlinks

**40-gpg-passstore:** Configures gpg-agent, tests GPG signing, clones password-store repository

**50-brewfile:** Installs packages from `~/.zshrcd/conf.d/Brewfile`, handles errors gracefully

**60-claude-plugins:** Updates marketplaces, installs superpowers plugins, clones devops-toolkit (contains agents and skills)

**90-finalize:** Runs health checks, verifies configurations, generates completion report

### Idempotency

The bootstrap system is designed to be idempotent:

- Each phase checks if work is already done before proceeding
- Phases create marker files in `~/.bootstrap-markers/` when completed
- Re-running bootstrap skips completed phases
- To force re-run a phase: `rm ~/.bootstrap-markers/NN-phase-name.sh.complete`

### Logs and Reports

- **Logs:** Saved to `~/.bootstrap-logs/bootstrap-YYYYMMDD-HHMMSS.log`
- **Reports:** Generated in `~/.bootstrap-report-YYYYMMDD-HHMMSS.txt`
- Both contain detailed information about what was installed and configured

### Extending the Bootstrap System

To add new phases:

1. Create a new script: `~/.config/yadm/bootstrap.d/NN-phase-name.sh`
2. Make it executable: `chmod +x ~/.config/yadm/bootstrap.d/NN-phase-name.sh`
3. The orchestrator will automatically discover and run it in numerical order

Example phase template:

```bash
#!/bin/bash
set -uo pipefail

# Color output helpers
info() { echo "[INFO] $*"; }
warn() { echo "[WARN] $*"; }
error() { echo "[ERROR] $*"; }
success() { echo "[✓] $*"; }

main() {
    info "Running my custom phase..."

    # Check if work already done (idempotency)
    if [[ -f ~/.my-phase-complete ]]; then
        success "Phase already completed"
        return 0
    fi

    # Do the work...

    # Mark as complete
    touch ~/.my-phase-complete
    success "Phase completed"
    return 0
}

main "$@"
```

### Troubleshooting

**Bootstrap fails at prerequisites:**
- Ensure GPG key is imported: `gpg --list-secret-keys adab3ta@gmail.com`
- Check internet connection: `ping github.com`

**SSH key setup fails:**
- Run phase manually: `~/.config/yadm/bootstrap.d/30-ssh-keys.sh`
- Generate keys manually: `ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_moira`

**Brewfile installation has errors:**
- Normal for some packages (e.g., wireshark-app)
- Check what failed: `brew bundle --file=~/.zshrcd/conf.d/Brewfile check`
- Install failed packages manually

**Claude plugins don't install:**
- Ensure Claude Code app is installed: `ls /Applications/Claude.app`
- Launch Claude Code first, then re-run phase 60

### See Also

- **YADM Bootstrap Documentation:** `~/.config/yadm/README.md`
- **Bootstrap Logs:** `~/.bootstrap-logs/`
- **Phase Scripts:** `~/.config/yadm/bootstrap.d/`
