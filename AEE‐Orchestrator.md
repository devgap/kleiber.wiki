# AEE Orchestrator

> Kleiber's autonomous execution extension — a CEO Node architecture for running multi-agent pipelines without human oversight.

## Overview

The standard Kleiber pipeline is interactive: the Architect receives a request, decomposes it, delegates to Engineers, and surfaces results for human review at each milestone. This works well for session-based development where a human is present.

The **AEE Orchestrator** (Autonomous Execution Environment) is the extension that removes that assumption. It is designed for long-running, unattended pipelines — background builds, scheduled refactors, overnight migrations — where a human will not be watching every step. The AEE Orchestrator introduces a CEO Node that coordinates the full Kleiber agent team autonomously, from task intake through delivery, without requiring a human in the loop at intermediate stages.

The tradeoff is explicit: more autonomy means the hook layer becomes the only safety boundary. This page documents the architecture, the safety model, and when (and when not) to use it.

---

## CEO Node Architecture

In the standard pipeline, the human acts as the implicit orchestrator — they issue requests, review outputs, and decide when to proceed. The AEE Orchestrator replaces this role with a **CEO Node**: a persistent Opus-class agent that holds session state, manages task queues, coordinates sub-agents, and handles exception routing without surfacing every decision to a human.

```
Scheduled Trigger / API Call / Event
              │
              ▼
┌─────────────────────────────────────────────┐
│              CEO Node (Opus)                │
│  • Maintains task queue                     │
│  • Tracks session state                     │
│  • Routes work to sub-agents                │
│  • Handles exceptions and retries           │
│  • Escalates only when hooks force halt     │
└──────────────────┬──────────────────────────┘
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
  ┌─────────┐ ┌─────────┐ ┌─────────┐
  │Frontend │ │Backend  │ │Validator│
  │Engineer │ │Engineer │ │ (Haiku) │
  │(Sonnet) │ │(Sonnet) │ │         │
  └────┬────┘ └────┬────┘ └────┬────┘
       └───────────┴───────────┘
                   │
                   ▼
            ┌─────────┐
            │ Scribe  │
            │ (Haiku) │
            └─────────┘
```

The CEO Node is not a new agent role — it is the Architect agent operating in a persistent, queue-driven mode rather than request-response mode. The same Cheapest-Reliable Routing rules apply. The same hooks fire. What changes is the session lifecycle: instead of ending when the human closes Claude Code, the session continues until the task queue is empty or a hook forces a halt.

---

## What Changes in Autonomous Mode

### Task Intake

In standard mode, the user types a request. In AEE mode, the CEO Node accepts work from three sources:

- **Scheduled triggers** — cron-style tasks defined in the skill file (e.g., "run dependency audit every Monday")
- **API calls** — a lightweight webhook endpoint that queues tasks programmatically
- **Event hooks** — pipeline events that auto-queue follow-on work (e.g., a failing test automatically queues a debugging task)

### Exception Handling

In standard mode, the human decides what to do when something goes wrong. In AEE mode, the CEO Node handles exceptions according to a decision tree defined in the skill file:

| Condition | CEO Node Action |
|---|---|
| Ralph Loop triggered | Halt sub-agent, log error, skip task, continue queue |
| Destructive command blocked | Log block, flag task for human review, continue queue |
| Type check fails | Return error to Engineer, retry up to configured limit |
| Validator withholds sign-off | Retry once, then flag task, continue queue |
| Brand drift detected | Route to Scribe for correction, re-run drift check |
| Unhandled exception | Halt full session, escalate to human |

The goal is to keep the queue moving on recoverable errors while escalating only genuinely unrecoverable situations. An unhandled exception — anything not covered by the hook layer — is the one condition that always surfaces to the human.

### Human Escalation

The CEO Node escalates to a human in exactly two cases:

1. **A hook forces a halt** — the Ralph Loop Guard halts execution and flags a task. The CEO Node logs this, pauses that task, and continues the rest of the queue. At session end (or at a configured check-in interval), it delivers a summary of all flagged items.
2. **An unhandled exception occurs** — anything outside the hook coverage model triggers an immediate session halt and notification.

Everything else is handled autonomously. The design principle is: **the CEO Node should never need to ask a human for something the hooks already cover.**

---

## Safety Model

The AEE Orchestrator's safety model is entirely hook-dependent. In standard mode, the human provides a backstop — if the pipeline produces something wrong, the human catches it before it ships. In AEE mode, that backstop is gone. The hooks are the only line of defense.

This has two practical implications:

**1. Hooks cannot be disabled in AEE mode.**
The Ralph Loop Guard and Destructive Command Blocker are mandatory in any AEE session. The skill file validator will refuse to start an AEE session if either is disabled. The other three hooks are strongly recommended but can be disabled with an explicit override flag and a justification comment in the skill file.

**2. Quality gate thresholds should be tightened.**
In a human-supervised session, a Validator that misses a type error is inconvenient — the human will catch it. In an unattended session, that miss propagates into the next task, and the next, until the queue is done and the human discovers a pile of cascading failures. The recommended AEE skill file configuration sets `Task Completion Blocker` to `requires: both` (Validator sign-off AND tests pass) and reduces the Ralph Loop threshold from 3 to 2.

---

## AEE Skill File Configuration

AEE sessions use the same `orchestration.md` skill file format with one additional section:

```markdown
## AEE Configuration

mode: autonomous
check-in-interval: 4h
escalation-email: team@example.com

scheduled-tasks:
  - name: Dependency Audit
    cron: "0 9 * * 1"
    prompt: "Run npm audit. For each high-severity vulnerability, open a task to update the affected package."

  - name: Type Coverage Report
    cron: "0 8 * * *"
    prompt: "Run tsc --noEmit and report any new type errors introduced since yesterday's last commit."
```

**`mode`** — set to `autonomous` to enable AEE. Any other value runs standard interactive mode.

**`check-in-interval`** — how often the CEO Node sends a progress summary (even if no escalation is needed). Keeps humans informed without requiring their presence.

**`escalation-email`** — where the CEO Node sends halt notifications and end-of-session summaries.

**`scheduled-tasks`** — cron-scheduled prompts the CEO Node processes autonomously. Each task is a natural-language prompt that the Architect decomposes and routes as normal.

---

## When to Use AEE Mode

AEE mode is appropriate when:

- The work is well-defined and the success criteria are unambiguous (tests pass, types compile, no lint errors)
- The hook layer fully covers the failure modes you care about
- A human will review outputs after the session, not during it
- The cost of a missed error is recoverable — a bad commit can be reverted

AEE mode is **not** appropriate when:

- The task requires judgment calls the skill file hasn't anticipated
- The codebase is in an unstable state (high existing type errors, broken tests)
- The changes are irreversible (database schema migrations, infrastructure changes)
- This is the first time running Kleiber on the project — run at least one supervised session first to validate the routing rules and hook configuration

---

## Further Reading

- [Architecture](Architecture) — The standard pipeline that AEE mode extends
- [Hooks](Hooks) — The 5 hooks that serve as the primary safety layer in autonomous mode
- [Agent-Roles](Agent-Roles) — The roles the CEO Node coordinates
- [Orchestration-Skill](Orchestration-Skill) — The skill file format, including the AEE Configuration section