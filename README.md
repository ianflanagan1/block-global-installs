# block-global-installs

A Claude Code hook that stops Claude changing the software or settings your whole machine or user account shares, so tools go into a project's [devbox](https://www.jetify.com/devbox) `devbox.json` (`devbox add`) instead. A project's own `devbox.json` is the project's business: Claude may change it, its packages and env (a Go toolchain pin among them) included.

## What it blocks

The `PreToolUse` hook (`scripts/block-global-installs.sh`) reads every Bash command Claude is about to run and refuses it (exit 2) when it contains:

- brew `install`/`reinstall`/`upgrade`/`tap`/`link`/`bundle`, MacPorts, `mas install`, `installer -pkg`, `softwareupdate -i`
- global npm, pnpm and bun packages (`-g`/`--global`), `yarn global add`
- `pipx install`, `uv tool install`, `cargo install`, `go install`, `gem install`, `composer global require`
- `nix-env -i`, `nix profile install`
- `pip install` outside a virtualenv (a `.venv/` path, `devbox run`, `uv pip`, poetry and pipenv count as inside one)
- a download piped into a shell (`curl … | sh`, `sh -c "$(curl …)"`)
- any `sudo`

The refusal tells Claude to use the project's devbox and to ask you first, and to ask you to add a tool used across projects to global devbox.

Project-local installs (`devbox add`, `composer install`, `npm install` without `-g`) and read-only commands (`brew list`, `npm ls -g`) pass.

It checks each part of a chained command (`cd x && brew install y`) and full paths (`/opt/homebrew/bin/brew`). It can't tell a quoted string from a command, so `git commit -m "drop brew install"` is refused too; commit with `-F` and a message file instead.

### Global devbox

Global devbox is shared by every project and shell, so you change it yourself. The hook refuses:

- `devbox global add`, `rm`, `update`, `install` and `pull`
- a `devbox add`, `rm`, `update`, `install` or `pull` pointed at global devbox's config (`--config ~/.local/share/devbox/global/default`, or `$(devbox global path)`)
- a shell edit of a file under `…/devbox/global/` (`sed -i`, `perl -i`, a redirect, `tee`, `sponge`, `mv`, `cp` or `rm` onto it)
- an Edit, MultiEdit or Write of a file under `…/devbox/global/`

`devbox global list`, `path`, `shellenv` and `run`, and reading its files, pass. The shell-edit check can't tell a source from a target, so `cp` from a global devbox file is refused too.

### Go settings

`go env -w` and `go env -u` write Go's settings for every project of the user, so the hook refuses both, whatever the variable. The refusal tells Claude to set what a project needs in its own `devbox.json` env, or to ask you. Reading them (`go env GOTOOLCHAIN`) passes, and so does a change to a project's Go toolchain pin, which the project's own checks verify.

It needs `jq`. Without it the hook lets every call through and reports an error on each one, so a missing `jq` is visible rather than silently unchecked.

It only limits Claude. Commands you run yourself are unaffected.

## Install

Clone to `~/projects/claude/block-global-installs`, then add the hook to `~/.claude/settings.json`. It runs straight from the clone, so changes to it apply from the next command. Its matcher names Edit, Write and MultiEdit as well as Bash, so it sees edits of global devbox's config:

```json
"hooks": {
  "PreToolUse": [
    {
      "matcher": "Bash|Edit|Write|MultiEdit",
      "hooks": [
        {
          "type": "command",
          "command": "bash \"$HOME/projects/claude/block-global-installs/scripts/block-global-installs.sh\""
        }
      ]
    }
  ]
}
```

Pair it with a rule in `~/.claude/CLAUDE.md` saying what to do instead, so Claude reaches for devbox before it hits the hook:

```markdown
## Installing software

Never install software globally on this machine. When a tool is missing, add it to the project's devbox (`devbox add <pkg>`, then `devbox run -- …`), and ask me first. For a tool used across projects, ask me to add it to global devbox (`devbox global add <pkg>`); don't change global devbox yourself.
```

## Development

```sh
devbox run -- task setup   # once after cloning: turn on the git pre-commit hook
devbox run -- task check   # ShellCheck and the shunit2 tests, failing on any problem
```

Before each commit the hook runs `task pre-commit`, which runs the same checks in a few seconds. Stage everything first (`git add -A`): the hook refuses a commit that leaves changes unstaged or files untracked. The hook runs from this checkout in every Claude Code session, so the pre-commit hook is what keeps a broken script out of every session.

To run parallel Claude Code sessions, each in its own worktree, start each with `task agent:start` from the repository root. That needs the agent-worktrees repository checked out at `~/projects/go/agent-worktrees`; the other tasks work without it.
