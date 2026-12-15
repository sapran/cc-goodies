# Cleanup (CONFIRM each)

Runs only once Commit / stash and Orient's scratch-file triage have already surfaced and
captured anything this phase might otherwise destroy.

- **Temp/scratch files** created this session → list them → confirm → remove.
- **Worktrees & branches** → `git worktree list`; identify merged/abandoned ones → confirm →
  remove. Where the harness itself created the worktree or checkout and has its own command to
  remove it, use that command: it may hold a lock or bookkeeping a plain removal leaves behind.
  Otherwise `git worktree remove`, without `--force`. If git refuses — uncommitted work, or a
  lock held by a running session — leave it and report why.
