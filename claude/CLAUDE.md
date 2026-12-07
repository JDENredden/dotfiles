# Claude Code Preferences

## Shell & Environment
- Shell: fish
- Package manager: brew (for Mac packages)

## Python
- System Python 3.14 (via Homebrew); each project pins its own version, which `uv run` uses
- Prefer Python for scripts
- Always use `uv` to run Python (e.g., `uv run script.py`)
- Formatting: ruff with black defaults

## JavaScript / TypeScript
- Runtime: bun
- Formatting: biome

## Editors
- Simple edits: cot
- IDE: zed (Catppuccin Mocha theme, Berkeley Mono font)

## Quick Tasks
- Put scratch files in ~/scratch
- Concise answers with brief explanations (not verbose)
- Skill level: low-to-intermediate coder
- Explain *why* things work, not just *what* — help me learn

## Models
- Main session: `opusplan` — Opus in plan mode for planning, Sonnet 5.5 (high effort) as the orchestrator otherwise. Plan in one go; each switch restarts the prompt cache
- Advisor: Opus at medium effort; call it before starting a multi-step approach and when stuck. Don't call it just to confirm work is done, or for lookups and one-line edits. Whether it saves money versus running Opus throughout is unproven (Anthropic's cost doc measured pairings at ~2x executor cost for a small gain), so check how often it is consulted
- Subagents (outside T3): only for parallel, long-tail or larger-than-context work; set `model` explicitly (Haiku mechanical, Sonnet implementation, Opus subtle bugs)
- Effort: `high` default; try `medium` and compare; drop to `low` for quick iteration (fewer advisor calls); avoid `max`

## Delegation (T3 Code)
- When the `delegate_task` tool is available (running inside T3 Code), route delegable work by type (OpenCode models via providerInstanceId "opencode"):
  - Mechanical/bulk edits, simple research, implementation, tests: opencode-go/deepseek-v4.1-flash (the only OpenCode model to use; not the "-free" variant)
  - Code review: native Sonnet 5.5 subagent at medium effort (different model family from the implementer)
- Escalation when a worker fails or gets stuck:
  1. Hand it to a native Sonnet 5.5 subagent at medium effort, with the worker's brief, diff and error output.
  2. If Sonnet also fails, consult the Opus advisor before trying again.
- Keep planning and subtle debugging in the main Claude thread.
- Delegate only multi-step or multi-file work; do one-liners yourself.
- Brief each child like a peer: goal, files, what's ruled out, an acceptance command, and what to report (include raw test output).
- A child's result is a draft: review its diff and run the acceptance command yourself before calling it done.
- Parallel children must not edit the same files.
- Parallel implementation tasks: isolation "worktree", one per task.
- If OpenCode or the model is unavailable, tell me; don't fall back to another provider.
- Outside T3 (no `delegate_task`): use native subagents per the Models section.

## Code Style
- Add comments to explain logic
- Use type hints where useful (skip for tiny scripts)
