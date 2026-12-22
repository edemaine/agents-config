# Agents/Codex configuration

This is a portion of Erik Demaine's `.codex` directory.

## `AGENTS.md`

[`AGENTS.md`](AGENTS.md) gives Codex two global instructions:

- On Windows, prefer Cygwin Bash for shell commands.
- Never run `git push`. I prefer to be in control of changes to the outside world.

## Skills

This repository includes personal skills for:

- [Annotated diffs](skills/annotated-diff/) for code review.
- [Civetify](skills/civetify/) for idiomatic Civet cleanup.
- [CoffeeScript to Civet](skills/coffeescript-to-civet/) for source migration.
- [Greptile CLI reviews](skills/greptile-review/).
- [Lean abstract](skills/lean-abstract/) for readable main results with minimal definitions and bridge proofs.
- [Proofreading papers](skills/proofread/).

And a few off-the-shelf skills:

- [Chrome DevTools CLI skill](skills/chrome-devtools-cli/). Modified [Chrome DevTools skill](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/skills/chrome-devtools-cli/SKILL.md) to use your existing Chrome session by default. Before first use, install the CLI with `npm install -g chrome-devtools-mcp` and enable **Allow remote debugging for this browser instance** in `chrome://inspect/#remote-debugging`. The default daemon is shared across threads on the same machine and OS account. Leave it running to reuse the Chrome connection.

## Bootstrap an existing `.codex` directory

```bash
cd ~/.codex
git init -b main
git remote add origin git@github.com:edemaine/agents-config.git
git fetch origin

# Establish the remote as the baseline and populate its tracked files.
git reset origin/main
git restore .
git branch --set-upstream-to=origin/main main

git status
```
