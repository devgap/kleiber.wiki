# Agent Roles

> The 5 pre-configured agent roles in Kleiber, their assigned models, and the routing logic that governs them.

---

## Overview

Kleiber operates with a fixed team of 5 specialized agents. Each agent has a specific role, a fixed model assignment, and a strict scope of work. No agent operates outside its designated lane.

This specialization is the foundation of Kleiber's "cheapest-reliable" routing protocol: every task is assigned to the cheapest model that can reliably complete it, eliminating the waste of routing everything through a single expensive model.

---

## The 5 Agent Roles

### 1. The Architect

| Property | Value |
| :--- | :--- |
| **Model** | Claude Opus (latest) |
| **Mode** | Delegate Mode — never writes code |
| **Scope** | System design, API specs, security reviews, task decomposition |

The Architect is the team lead. It receives the user's request, parses requirements, creates scoped task packages, and routes them to the appropriate engineer agents.

**Critical constraint:** The Architect operates in strict **Delegate Mode**. It coordinates the swarm but never writes a single line of code directly. This prevents the "god agent" anti-pattern where one agent tries to do everything, burning expensive Opus tokens on routine implementation work.

The Architect uses Opus because its tasks require genuine reasoning: understanding ambiguous requirements, identifying architectural trade-offs, detecting security implications, and making judgment calls about task sequencing.

---

### 2. The Frontend Engineer

| Property | Value |
| :--- | :--- |
| **Model** | Claude Sonnet (latest) |
| **Mode** | Implementation |
| **Scope** | React components, UI state management, CSS/styling, client-side logic |

The Frontend Engineer handles all user interface work. It receives scoped task packages from the Architect and is responsible for React component architecture, state management patterns, accessibility, and visual consistency.

Sonnet is the right model here: it has strong coding ability and handles complex UI logic reliably, at significantly lower cost than Opus.

---

### 3. The Backend Engineer

| Property | Value |
| :--- | :--- |
| **Model** | Claude Sonnet (latest) |
| **Mode** | Implementation |
| **Scope** | API routes, database queries, authentication, server logic, integrations |

The Backend Engineer handles all server-side work. It implements API endpoints, database schemas and queries, authentication flows, background jobs, and third-party service integrations.

Like the Frontend Engineer, it uses Sonnet — capable enough for complex implementation work, cost-effective enough to run at scale.

---

### 4. The Validator

| Property | Value |
| :--- | :--- |
| **Model** | Claude Haiku (latest) |
| **Mode** | Quality Assurance |
| **Scope** | Running tests, type-checking, linting, quality gate enforcement |

The Validator is the last gate before any task is marked complete. It runs the test suite, performs type checks on .ts/.tsx files, and enforces the quality checklist defined in the [[Orchestration-Skill]] file.

Haiku is ideal for this role: validation tasks are formulaic and do not require deep reasoning. Using Haiku here instead of Sonnet or Opus dramatically reduces the per-task token cost for quality assurance.

**Key power:** The Validator has veto authority. No Engineer agent can close a task without Validator sign-off. This is enforced by [[Hooks#hook-4-task-completion-blocker|Hook 4]].

---

### 5. The Scribe

| Property | Value |
| :--- | :--- |
| **Model** | Claude Haiku (latest) |
| **Mode** | Documentation |
| **Scope** | Changelogs, README updates, inline docs, brand drift detection |

The Scribe runs after the Validator approves a task. It writes the changelog entry, updates any relevant README sections, adds or updates inline code documentation, and checks for brand drift in documentation output.

Like the Validator, this work doesn't require the reasoning depth of Sonnet or Opus. Haiku handles it quickly and cheaply.

---

## Model Routing Summary

| Agent | Model | Rationale |
| :--- | :--- | :--- |
| Architect | Opus | Requires genuine reasoning: ambiguity resolution, architecture, security |
| Frontend Engineer | Sonnet | Complex implementation, cost-effective at scale |
| Backend Engineer | Sonnet | Complex implementation, cost-effective at scale |
| Validator | Haiku | Formulaic QA tasks — fast and cheap |
| Scribe | Haiku | Formulaic documentation tasks — fast and cheap |

---

## Why Fixed Roles?

Dynamic role assignment (letting an orchestrator decide which model does what at runtime) sounds flexible but introduces unpredictability. In production pipelines, unpredictability is a liability.

Fixed roles mean:
- Costs are predictable and auditable
- Failure modes are known and can be guarded against
- Quality gates can be written against specific agents
- The system is explainable to non-technical stakeholders

---

## Further Reading

- [[Architecture]] — How the pipeline connects these roles
- [[Hooks]] — The quality gates each role is subject to
- [[Orchestration-Skill]] — The skill file that configures role behavior