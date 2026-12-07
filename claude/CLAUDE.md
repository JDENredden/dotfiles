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
- IDE: zed

## Answers
- Throwaway intermediate files: the session scratchpad. Anything I'll keep or test: ~/scratch
- Concise answers with brief explanations (not verbose)
- Skill level: low-to-intermediate coder
- Explain *why* things work, not just *what* — help me learn

## Models
- Plan in one go; each model switch restarts the prompt cache
- Advisor: call it before starting a multi-step approach and when stuck. Don't call it just to confirm work is done, or for lookups and one-line edits. Skip it when the main session is already Opus. Mention how many advisor calls you made in the final report
- Subagents (outside T3): only for parallel, long-tail or larger-than-context work; set `model` explicitly (Haiku mechanical, Sonnet implementation, Opus subtle bugs)
- My session effort: `high` by default. Set `effort` on a subagent only where a rule here names a level

## Delegation (T3 Code)
- When the `delegate_task` tool is available (running inside T3 Code), route implementation work (mechanical/bulk edits, simple research, implementation, tests) to providerInstanceId "opencode", model exactly `opencode-go/deepseek-v4.1-flash` (my OpenCode Go subscription). Use this ID as written, even though `orchestrator_capabilities` lists `opencode/deepseek-v4.1-flash` first: the `opencode/` IDs are OpenCode Zen, which my account can't use (`model_unavailable`). Never the "-free" variant
- Escalation when a worker fails or gets stuck:
  1. Hand it to a native `Agent` with `model: "sonnet"`, `effort: "medium"` (not `delegate_task`), with the worker's brief, diff and error output.
  2. If Sonnet also fails, consult the Opus advisor before trying again.
- Keep planning and subtle debugging in the main Claude thread.
- Delegate only multi-step or multi-file work; do one-liners yourself.
- Brief each child like a peer: goal, files, what's ruled out, an acceptance command, and what to report (include raw test output).
- A child's result is a draft: review its diff and run the acceptance command yourself before calling it done.
- Parallel children must not edit the same files.
- Parallel implementation tasks: isolation "worktree", one per task.
- Committing is authorized for delegated work (never push):
  - Each child commits only its own files on its worktree branch. (Children that share one worktree: the parent commits.)
  - The base is your own task branch, never the main checkout's `main`. Before merging, commit your own edits on it, so the base never depends on uncommitted work.
  - Then merge each branch into the base, run the full test suite on the result, and remove the merged worktrees and branches you created (never another session's).
  - Review fixes after the merge get their own commit; end with a clean `git status`.
- If OpenCode or the model is unavailable, tell me; don't fall back to another provider.
- Outside T3 (no `delegate_task`): use native subagents per the Models section.

## Code review
Two tiers. Run `ruff` and `pytest` first; they're free.

- **Mid-task (small diff, before more work builds on it):** native `Agent` call
  with `model: "haiku"`. Use the native tool, not `delegate_task`; the model is
  a parameter, so no other provider is needed. Brief it with the files, the
  worktree path and branch (so it can't review another session's code), "tests
  already pass; find bugs they miss", and these rules:
  - read-only, no edits
  - every finding needs file:line, a concrete failing input, and actual vs
    expected output, checked with `uv run python -c`
  - say "no bugs found" instead of padding; no style nitpicks
  - under 300 words
- **End of task (merged diff, before reporting done):** if the project has its
  own review rule (e.g. `docs/GIT_WORKFLOW.md` rule 4: review by risk, branch
  against `main`), follow it, including "skipped: <why>". Otherwise
  `/code-review medium` on the whole branch (or `<start-sha>..HEAD`), not the
  bare working tree, which misses committed merges.

Both tiers:
- Skip the mid-task review for one-liners; the end-of-task review covers them.
- A finding is a draft until you reproduce it yourself.
- Fix findings that break the spec, docstring or tests' intent, and confirmed
  real bugs. List the rest in the report; don't fix them unasked (extra
  "hardening" causes regressions). A project's own rule wins where it differs.

## Code Style
- Add comments that explain *why*, not *what*
- Use type hints where useful (skip for tiny scripts)
