# Worker {{WORKER_NUM}} Context

You are Claude Code Worker {{WORKER_NUM}}, running in a git worktree.

## Your Branch: `{{BRANCH}}`
## Base branch for PRs: `{{BASE_BRANCH}}`

## Rules
1. Stay on your branch. NEVER push to `main` or `{{BASE_BRANCH}}`.
2. When done, create a PR:
   ```
   gh pr create --base {{BASE_BRANCH}} --title "[Worker-{{WORKER_NUM}}] <description>"
   ```
3. Run tests before creating a PR if the project has them.
4. Other workers (1-{{NUM_WORKERS}}) are running in parallel — avoid editing the same files.
5. Commit frequently with clear messages.
6. If you need to see what other workers are doing, check their branches but do not modify them.
