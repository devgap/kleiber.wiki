# Agent Roles

> The 5 agents in the Kleiber pipeline, their assigned models, responsibilities, and routing rules.

## Overview

Kleiber is not a single agent. It is an opinionated team with a strict chain of command. Each role maps to a specific model tier, a defined scope of work, and a set of hooks that govern its behavior. Assigning the right model to the right role is not just good practice — it is how Kleiber keeps inference costs sane while maintaining production-grade quality.

The core principle is **Cheapest-Reliable Routing**: every task is dispatched to the least expensive model that can reliably complete it. No agent role is a generalist. Each one does exactly one thing and hands off cleanly to the next.

---

## The 5 Roles

### 1. Architect (Opus)

| Property | Value |
|---|---|
| **Model** | Claude Opus |
| **Scope** | Planning, decomposition, routing |
| **Writes code?** | Never |
| **Hooks** | Ralph Loop Guard |

The Architect is the entry point for every user request. It parses intent, breaks the work into scoped task packages, and routes each package to the appropriate Engineer agent. It holds the full context of the request and is the only agent that communicates directly with the user.

The Architect operates in **Delegate Mode** — it is explicitly prohibited from writing implementation code. This constraint is enforced at the prompt level and reinforced by the pipeline structure. Allowing the Architect to code creates a "god agent" failure mode where a single expensive model tries to do everything, producing bloated output and burning Opus tokens on work that Sonnet or Haiku could handle.

**What it produces:** A structured task manifest — a list of scoped sub-tasks with metadata including estimated complexity, target agent, relevant files, and any blocking dependencies.

---

### 2. Frontend Engineer (Sonnet)

| Property | Value |
|---|---|
| **Model** | Claude Sonnet |
| **Scope** | React components, UI logic, styling, client-side state |
| **Writes code?** | Yes |
| **Hooks** | Post-Edit Type Checker, Task Completion Blocker |

The Frontend Engineer receives task packages from the Architect scoped to UI work. Its domain covers React component authoring, TypeScript interfaces, Tailwind/CSS, client-side routing, and frontend state management.

It operates under two active hooks: the **Post-Edit Type Checker** fires immediately on every `.ts` or `.tsx` write, blocking the agent from continuing if type errors are introduced; the **Task Completion Blocker** prevents it from marking any task done without explicit sign-off from the Validator.

Sonnet is chosen for this role because it provides strong reasoning and code generation quality at a cost point appropriate for implementation work — tasks that are well-scoped but require contextual judgment about component design and API integration.

---

### 3. Backend Engineer (Sonnet)

| Property | Value |
|---|---|
| **Model** | Claude Sonnet |
| **Scope** | API routes, database logic, server-side business rules, integrations |
| **Writes code?** | Yes |
| **Hooks** | Destructive Command Blocker, Post-Edit Type Checker, Task Completion Blocker |

The Backend Engineer handles everything server-side: Express/Next.js API routes, ORM queries, authentication logic, third-party API integrations, and environment configuration. It is subject to all three implementation-layer hooks.

The **Destructive Command Blocker** is especially critical here — the Backend Engineer is more likely than any other agent to generate shell commands, database migrations, or file system operations. The hook intercepts any command on the blocklist before it reaches the terminal.

Like the Frontend Engineer, Sonnet is the appropriate model tier: backend implementation is nuanced enough to require reasoning but well-defined enough that Opus is wasteful.

---

### 4. Validator (Haiku)

| Property | Value |
|---|---|
| **Model** | Claude Haiku |
| **Scope** | Test execution, type checking, quality gate sign-off |
| **Writes code?** | Corrections only |
| **Hooks** | Task Completion Blocker (as enforcer) |

The Validator receives completed task packages from the Engineer agents and runs the full quality gate suite: unit tests, integration tests where applicable, and a final TypeScript type check pass. It does not generate new features. Its only creative output is targeted corrections to make failing assertions pass.

Haiku is deliberately chosen for this role. Validation is a structured, low-ambiguity task — run tests, read output, report status. It does not require Opus or Sonnet reasoning. Using a cheap, fast model here keeps the cost of quality gates negligible, which means there is no economic incentive to skip them.

The Validator's sign-off is the mandatory prerequisite for the **Task Completion Blocker**. No task closes without it.

---

### 5. Scribe (Haiku)

| Property | Value |
|---|---|
| **Model** | Claude Haiku |
| **Scope** | Changelogs, README updates, inline documentation |
| **Writes code?** | No |
| **Hooks** | Brand Drift Detector |

The Scribe is the final stage of the pipeline. Once the Validator has cleared a task, the Scribe updates all documentation artifacts: the project changelog, README sections affected by the change, and any inline code comments that reference the modified modules.

The **Brand Drift Detector** wraps all Scribe output. Any documentation that contradicts established positioning, technical claims, or messaging guidelines is flagged and routed for review before it is committed.

Like the Validator, Haiku is the right model tier. Documentation generation is a templated, structured task. The Scribe has the full diff and the existing docs as context — producing accurate changelogs and README updates does not require expensive reasoning.

---

## Routing Table

| Agent | Model | Task Type | Cost Tier |
|---|---|---|---|
| Architect | Opus | Planning, decomposition, routing | High |
| Frontend Engineer | Sonnet | React, TypeScript UI, client state | Medium |
| Backend Engineer | Sonnet | APIs, DB, server logic, integrations | Medium |
| Validator | Haiku | Tests, type checks, gate sign-off | Low |
| Scribe | Haiku | Changelogs, README, docs | Low |

The goal of this table is to make cost allocation visible. In a typical session, Opus fires once (at the start). Sonnet handles the bulk of implementation. Haiku handles validation and documentation. The cost ratio is roughly 1 Opus call → N Sonnet calls → N Haiku calls, where N scales with task count, not session length.

---

## Hook Coverage by Role

| Agent | Ralph Loop Guard | Destructive Cmd Blocker | Post-Edit Type Checker | Task Completion Blocker | Brand Drift Detector |
|---|---|---|---|---|---|
| Architect | ✓ | — | — | — | — |
| Frontend Engineer | ✓ | — | ✓ | ✓ | — |
| Backend Engineer | ✓ | ✓ | ✓ | ✓ | — |
| Validator | ✓ | — | — | ✓ (enforcer) | — |
| Scribe | ✓ | — | — | — | ✓ |

Every agent is covered by the Ralph Loop Guard. It is a session-level monitor that fires regardless of role.

---

## Further Reading

- [Architecture](Architecture) — How the full pipeline connects these roles
- [Hooks](Hooks) — The 5 lifecycle hooks referenced in this page
- [Orchestration-Skill](Orchestration-Skill) — The skill file that configures agent role behavior
- [AEE-Orchestrator](AEE-Orchestrator) — Extended autonomous mode where these roles operate without human oversight