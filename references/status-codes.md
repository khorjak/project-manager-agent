# Status Codes & Symbols Reference

## Task Status

| Symbol | Code | Meaning |
|--------|------|---------|
| ⬜ | PENDING | Task not yet started; dependencies not complete |
| 🔄 | IN PROGRESS | Subagent is actively working on this task |
| 👁 | IN REVIEW | Reviewer subagent is evaluating this task |
| 🔁 | REVISION N/5 | Reviewer blocked; implementer revising (N = attempt number) |
| ✅ | DONE | Reviewer approved |
| ❌ | BLOCKED | Escalated to user after 5 failed revision attempts |
| ⏸ | PAUSED | Work paused due to ambiguity or user input required |

## Task Types

| Code | Meaning |
|------|---------|
| SCAFFOLD | Project setup, folder structure, config, dependencies |
| TEST | Write unit/integration tests before implementation |
| IMPLEMENT | Write the feature implementation to make tests pass |

## Complexity Levels

| Level | Meaning |
|-------|---------|
| LOW | Single model, utility function, config file — one short task |
| MEDIUM | Service with a few methods, REST resource with CRUD |
| HIGH | Full subsystem (auth, payment, etc.) — should be split into sub-tasks |

## Review Categories

| Tag | Meaning |
|-----|---------|
| [SPEC] | Issue: implementation doesn't match spec requirements |
| [SECURITY] | Issue: security vulnerability or concern |
| [MAINTAINABILITY] | Issue: code will be hard to maintain, extend, or debug |

## Coverage

| Outcome | Action |
|---------|--------|
| 100% | Proceed automatically |
| < 100%, gap explained | Surface to user for consent before proceeding |
| < 100%, gap unexplained | Block — implementer must provide reason |

## Escalation Thresholds

| Event | Action |
|-------|--------|
| Ambiguity found (any phase) | Pause ALL tasks, surface to user |
| Review attempt 5 fails | Mark ❌ BLOCKED, surface to user |
| Coverage gap cannot be resolved | Surface to user, wait for consent |
| Language/framework unclear | Ask user before any other action |