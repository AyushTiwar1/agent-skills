---
name: dispatch-agents
description: Coordinate authorized coding workers in separate Git worktrees and integrate reviewed changes.
---

# dispatch-agents

1. When delegation is requested, split the task into independently reviewable changes. Record each worker scope and acceptance check.
2. Create one branch and worktree per worker from the agreed base. Assign each worker its paths and checks. Collect commits, test evidence and unresolved issues.
3. Review the combined diff and run integration checks. Merge only with authorization and follow repository rules. Preserve unfinished worktrees.
