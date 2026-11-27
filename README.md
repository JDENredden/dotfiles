# dotfiles

Fish shell, Ghostty, Zed + Claude Code config.

## Setup on a new machine

```fish
git clone <your-repo-url> ~/dotfiles
brew bundle --file ~/dotfiles/Brewfile   # CLI tools + the apps these configs need
fish ~/dotfiles/install.fish             # symlinks, uv tools (ty, marimo), tide, fisher
```

Then reinstall fish plugins:

```fish
fisher update
```

## What's included

### fish/
| File | Purpose |
|------|---------|
| `config.fish` | PATH, env vars, abbreviations |
| `fish_plugins` | Fisher plugin list |

### claude/
| File | Purpose |
|------|---------|
| `settings.json` | Permissions, hooks, status line config |
| `CLAUDE.md` | Global instructions for Claude |
| `hooks/claude-island-state.py` | Notification/status hook script |
| `statusline-command.sh` | Status line display script |
| `plugins/` | Local plugin marketplace (`dotfiles`), registered in `settings.json` |
| `plugins/ty-lsp/` | Python code intelligence via ty, so Claude matches Zed (replaces pyright-lsp) |

### zed/
| File | Purpose |
|------|---------|
| `settings.json` | Editor settings: fonts, theme, language servers (ty, ruff, biome), format-on-save |
| `tasks.json` | Command-palette tasks (uv/bun run, ruff, marimo) |

Extensions listed in `auto_install_extensions` install automatically on first launch.

### git/
| File | Purpose |
|------|---------|
| `gitconfig` | Identity, delta pager, pull/push defaults |
| `ignore` | Global gitignore (e.g. `.claude/settings.local.json` in every repo) |

### bat/
| File | Purpose |
|------|---------|
| `config` | Catppuccin Mocha theme |

## What's NOT included

- `fish_variables` — machine-specific universal variables (set manually)
- `~/.ssh/` — keys and sensitive config
- `~/.claude/projects/` — local session memory
- `~/.claude/plugins/cache/` — downloaded plugin data
