---
name: unified-workflow
version: 1.1.0
description: >
  RETIRED compatibility notice. Do not invoke for new orchestration; use the
  shared global kernel, orchestration-bridge, and selectively triggered
  Superpowers skills.
---

# Retired Unified Workflow

This workflow is retired. It previously imposed brainstorm, plan, worktree,
per-task TDD, review, verification, commit, and Beads steps on every task. Those
blanket gates conflict with the current work-first contract and must not be
used for new work.

Use the shared global kernel and `orchestration-bridge:orchestrator-stage`
instead. They keep ordinary medium work local, delegate only for material
benefit, allow focused risk-triggered red-green TDD, and run one risk-selected
final acceptance set after the cohesive outcome.

For version-sensitive external dependencies, query `@neuledge/context` with
the lockfile-routed package version. Use Context7 or first-party documentation
only when that local source is missing, stale, or insufficient.

Do not install templates or agents through this retired skill.
