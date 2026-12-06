# Brewfile — essentials only, plus everything these dotfiles depend on
# Install with: brew bundle

# Shell
brew "fish"

# Git
brew "git"
brew "gh"               # GitHub CLI
brew "git-delta"        # better diffs (git/gitconfig pager)
brew "lazygit"          # TUI git client

# Terminal tools
brew "eza"              # better ls
brew "bat"              # better cat
brew "fd"               # better find
brew "fzf"              # fuzzy finder (used by fzf.fish)
brew "jq"               # JSON — required by claude statusline
brew "yq"               # YAML

# Dev
brew "uv"               # Python runner (required by CLAUDE.md)
brew "ruff"             # Python linter
brew "biome"            # JS/TS formatter
brew "node"             # Node.js

# System
brew "btop"             # resource monitor
brew "asimov"           # exclude dev deps from Time Machine (asimov/config)
brew "curl"

# Apps these dotfiles configure or depend on
cask "ghostty"          # terminal (ghostty/config)
cask "zed"              # editor (zed/)
cask "coteditor"        # provides `cot`, the $EDITOR in config.fish
cask "secretive"        # SSH agent (SSH_AUTH_SOCK in config.fish)
cask "orbstack"         # Docker/Linux VMs (sourced in config.fish)
