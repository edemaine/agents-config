## Shell

For `exec_command` shell commands on Windows, prefer Cygwin Bash, via
`{"shell": "C:\\cygwin64\\bin\\bash.exe", "login": false}`
Use PowerShell only when the task specifically needs Windows-native shell behavior.

If you get a permission error such as `cannot open directory '.git': Permission denied`,
retry with `sandbox_permissions: "require_escalated"` and a narrow justification.

## Files

When creating a new file, `chmod -x` to make it not executable, unless it is
supposed to be (e.g. an executable script with `#!`).
Leave directories executable.

Prefer `apply_patch` for source edits. Preserve existing line endings,
encoding, and BOM unless explicitly asked to change them.

## Dangerous Actions

Do not take actions that affect the outside world without explicit permission.
For example:

* Do not `git push`.
* Do not write/edit GitHub posts. When I ask for posts, I usually want draft text that I can revise and submit myself.

## Worktree cleanup

Remove temporary and delegated worktrees as soon as they are no longer needed. Before removal,
verify that no active work depends on them and preserve any uncommitted or otherwise unique work.
Keep branches/commits and durable review evidence; do not retain large build caches in obsolete
worktrees. Include this cleanup when finishing or handing off a task.

## GitHub

When working on an existing PR from a fork, configure and verify that both
`@{upstream}` and `@{push}` point to the PR's actual head repository and branch.

## Writing

When drafting user-facing prose:

* Write concisely. Use few words while preserving meaning. Avoid repeating yourself.
* Don't say "lowering" when you mean "transpiling" or "compiling".
