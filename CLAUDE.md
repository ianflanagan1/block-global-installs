# block-global-installs

A Claude Code hook that refuses Bash commands and edits that would change the software or settings the whole machine or user account shares. It runs from this checkout in every session, through `~/.claude/settings.json`, so a broken commit here reaches every session at once.

## Checks

The git pre-commit hook, `.githooks/pre-commit`, which `task setup` turns on, runs `task pre-commit`. That task refuses to run while the working tree has unstaged changes or untracked files, so commit with `git add -A && git commit -m "…"`. No Claude Code hook checks this project: static-checks leaves alone a project with a `pre-commit` task.

Run each as `devbox run -- task <name>`:

| Task | Runs |
|---|---|
| `fix`, `fix:check` | Nothing: the scripts are formatted by hand |
| `lint` | Nothing: the project has no rules of its own yet |
| `analyze` | ShellCheck on the scripts in `scripts/` and, as `sh`, the tests in `tests/` |
| `test:unit` | The shunit2 tests, or just the test files given after `--` |
| `test:all` (alias `test`) | `test:unit`; there are no other tests |
| `pre-commit` | Refuses unless everything is staged, then `fix`, `lint`, `analyze`, `test:unit`, then `git add -A`; the hook and `task agent:land` run it |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`; for CI |

Parallel agent sessions each work in a slot of the agent worktree pool (`task agent:start`; see `~/projects/agent-worktrees/README.md`), configured by `.agent-worktrees.toml`. A slot is at `~/agent-worktrees/claude/block-global-installs/slot-NN`, so a path to anything outside the repository must not be relative.

@~/projects/agent-worktrees/AGENT.md
