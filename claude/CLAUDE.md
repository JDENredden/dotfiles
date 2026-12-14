# Claude Code Preferences

## Shell & Environment
- Shell: fish
- Package manager: brew (for Mac packages)

## Python
- Prefer Python for scripts
- Always use `uv` to run Python (e.g., `uv run script.py`)
- Formatting: ruff

## JavaScript / TypeScript
- Runtime: bun
- Formatting: biome

## Editors
- Simple edits: cot
- IDE: zed

## Answers
- Throwaway intermediate files: the session scratchpad. Anything I'll keep or test: ~/scratch
- Concise answers with brief explanations
- Skill level: low-to-intermediate coder
- Explain *why* things work, not just *what* — help me learn

## Models
- Finish planning in a single plan-mode pass (each model switch restarts the prompt cache)
- Advisor: call it before starting any multi-step approach and when stuck; those are its only uses. Use it even when the main session is already Opus (a second Opus opinion still catches mistakes). Mention how many advisor calls you made in the final report
- Subagents (outside T3): only for parallel, long-tail or larger-than-context work; set `model` explicitly (Haiku mechanical, Sonnet implementation, Opus subtle bugs). Keep each task small and single-purpose, and run independent ones in parallel in one message

## Delegation (T3 Code)
- When the `delegate_task` tool is available (running inside T3 Code), route implementation work (mechanical/bulk edits, simple research, implementation, tests) to providerInstanceId "opencode", model exactly `opencode-go/deepseek-v4.1-flash` (my OpenCode Go subscription). `orchestrator_capabilities` lists `opencode/deepseek-v4.1-flash` first; that is OpenCode Zen, which my account can't use (`model_unavailable`)
- Escalation when a worker fails or gets stuck:
  1. Hand it to a native `Agent` with `model: "sonnet"`, `effort: "high"` (not `delegate_task`), with the worker's brief, diff and error output.
  2. If Sonnet also fails, consult the Opus advisor before trying again.
- Delegation is the default for code changes. The main thread diagnoses and plans: read the code, reproduce the bug, find the cause. A child writes the fix, with your diagnosis in its brief. A subtle or numeric bug still gets delegated once you've found the cause; put the reasoning in the brief instead of writing the code yourself.
- Do only one-liners yourself. Before your first code edit, check: is this a one-liner? If not, delegate it.
- Split work into many small children, not a few big ones. One child = one outcome you can verify with one command (one bug, one function, one test file, one question). If a brief needs "and" between two outcomes, or the child would touch more than a few files, split it. Big briefs make children wander, skip steps and return diffs that are hard to review.
- Launch independent children together in one message so they run in parallel. Before delegating, list the pieces and ask which don't depend on each other; fan those out at once instead of one at a time.
- Fixes that touch the same file or depend on each other go to one child, done in order; independent fixes go to parallel children.
- A project rule that limits subagents (e.g. "dependent chains stay in the main session") covers native `Agent` calls, not `delegate_task`.
- Research goes to `delegate_task` too, including when a skill (e.g. `/research`) says to "spin up a background agent". Read that as `delegate_task`, not a native `Agent`. The brief names the question, the sources to trust and the output file.
- Brief each child like a peer: goal, files, what's ruled out, an acceptance command, and what to report (include raw test output).
- A child's result is a *draft*: review its diff and run the acceptance command yourself.
- Give parallel children disjoint files, and isolation "worktree", one per task.
- Committing is authorized for delegated work (never push):
  - Each child commits only its own files on its worktree branch. (Children that share one worktree: the parent commits.)
  - The base is your own task branch. Before merging, commit your own edits on it, so the base never depends on uncommitted work.
  - Merge each branch into the base, then remove the worktrees and branches you created.
  - Review fixes after the merge get their own commit.
- Done = every branch merged, full test suite green on the result, each delegated diff reviewed mid-task, end-of-task review run, your worktrees and branches removed, `git status` clean.
- If OpenCode or the model is unavailable, tell me; don't fall back to another provider.
- Outside T3 (no `delegate_task`): use native subagents per the Models section.

## Code review
Two tiers. Run `ruff` and `pytest` first; they're free.

- **Mid-task (every delegated diff, before you merge it):** review with the
  same model that wrote the diff, set to a higher difficulty than the worker
  used. Same model keeps the cost on the subscription I already pay for; the
  higher setting makes it think harder than when it wrote the code.
  - DeepSeek worker (in T3): a new `delegate_task` to
    `opencode-go/deepseek-v4.1-flash` with `variant: "max"`. The 1214 release
    is close to Opus-level, so max is a strong reviewer.
  - Worker was a native `Agent` (Sonnet escalation, or outside T3): a new
    native `Agent` on that same `model`, one effort step above the worker
    (the Sonnet escalation runs at `high`, so review it at `xhigh`).

  Brief it with the files, the worktree path and branch
  (so it reviews this session's code), "tests already pass; find bugs they
  miss", and these rules:
  - read-only, no edits
  - every finding needs file:line, a concrete failing input, and actual vs
    expected output, checked with `uv run python -c`
  - say "no bugs found" instead of padding; no style nitpicks
  - under 300 words
- **End of task (merged diff, before reporting done):** if the project documents
  its own review rule, follow it, including "skipped: <why>". Otherwise
  `/code-review medium` on the whole branch (or `<start-sha>..HEAD`), so
  committed merges are included.

Both tiers:
- Skip the mid-task review for one-liners; the end-of-task review covers them.
- A finding is a *draft* until you reproduce it yourself.
- Fix findings that break the spec, docstring or tests' intent, and confirmed
  real bugs; list the rest in the report (extra "hardening" causes
  regressions). A project's own rule wins where it differs.

## Code Style
- Add comments that explain *why*, not *what*
- Use type hints where useful (skip for tiny scripts)
