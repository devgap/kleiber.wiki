# Architecture

> How Kleiber orchestrates agent teams inside Claude CODE
![Create_image_kleiber_is_built_on_a_single_foundati_delpmaspu](https://github.com/user-attachments/assets/f6ffc4e0-24b0-47de-8bfd-919fae094396)
![Create_image_kleiber_is_built_on_a_single_foundati_delpmaspu](https://github.com/user-attachments/assets/f6ffc4e0-24b0-47de-8bfd-919fae094396)
![Uploading Create_image_kleiber_is_built_on_a_single_foundati_delpmaspu.png…]()
![Uploading Create_image_kleiber_is_built_on_a_single_foundati_delpmaspu.png…]()

ode

---

## Overview

Kleiber is built on a single foundational principle: **raw autonomy without governance is a liability**.

When you let experimental agents loose on a codebase without an opinionated orchestration layer, things break. Agents get stuck in infinite error loops. They run expensive models for trivial tasks. Occasionally, a hallucinating agent tries to execute `git push --force` or `rm -rf` directly in your terminal.

Kleiber addresses this by acting as a **conductor** — named after the legendary conductor Carlos Kleiber, famous for flawless coordination and absolute control. It doesn't just spawn agents; it disciplines them.

---

## Core Design Principles

### 1. Delegate Mode

The lead Architect agent **coordinates only** — it never writes code directly. All implementation is delegated to specialist Engineer agents. This mirrors the separation of concerns in enterprise IT: architects design, engineers build.

This prevents a common failure mode where a high-context "god agent" tries to do everything, producing bloated, inconsistent output and burning expensive model tokens on routine tasks.

### 2. Cheapest-Reliable Routing

Kleiber dynamically assigns every task to the **cheapest model that can reliably complete it**. Expensive reasoning models (Opus) handle only the work that genuinely requires them. Fast, cheap models (Haiku) handle validation, linting, and documentation.

See [[Agent-Roles]] for the full routing table.

### 3. Quality Gates at Every Stage

Five lifecycle hooks wrap the entire pipeline. No agent can mark a task complete, commit code, or pass control to the next stage without clearing the relevant gate.

See [[Hooks]] for full details.

### 4. Loop Detection

Kleiber tracks agent error history within a session. If an agent encounters the same error three or more times in a row — a "Ralph Loop" — Kleiber explicitly halts execution and surfaces the problem for human review rather than letting the agent spin indefinitely.

---

## The Agent Pipeline

```
User Request
     │
     ▼
┌─────────────────────────────────────────┐
│         Architect Agent (Opus)          │
│  • Parses requirements                  │
│  • Creates scoped task packages         │
│  • Routes to appropriate engineers      │
│  • NEVER writes code directly           │
└───────────────┬─────────────────────────┘
                │ delegates
     ┌──────────┴──────────┐
     ▼                     ▼
┌─────────────┐     ┌─────────────────┐
│  Frontend   │     │    Backend      │
│  Engineer   │     │    Engineer     │
│  (Sonnet)   │     │    (Sonnet)     │
│  React/UI   │     │  Routes/DB/API  │
└──────┬──────┘     └────────┬────────┘
       └──────────┬──────────┘
                  │ output passed to
                  ▼
┌─────────────────────────────────────────┐
│         Validator Agent (Haiku)         │
│  • Runs tests                           │
│  • Type-checks .ts/.tsx files           │
│  • Enforces quality gates               │
│  • Blocks completion if gates fail      │
└───────────────┬─────────────────────────┘
                │ on pass
                ▼
┌─────────────────────────────────────────┐
│          Scribe Agent (Haiku)           │
│  • Writes changelogs                    │
│  • Updates README/docs                  │
│  • Brand drift detection                │
└─────────────────────────────────────────┘
```

---

## Why "Kleiber"?

Carlos Kleiber was one of the greatest conductors of the 20th century. He was known not for dominating his musicians, but for creating an environment of absolute clarity — every player knew exactly what to do, when to do it, and at what tempo. The result was performances of remarkable precision and expressiveness.

That is exactly what this framework aims to do for AI agent teams.

---

## Further Reading

- [[Agent-Roles]] — The 5 roles, their models, and routing rules
- [[Hooks]] — The 5 lifecycle hooks and how they protect production
- [[Orchestration-Skill]] — The full orchestration skill file specification
- [[Case-Studies]] — Real-world projects built on this architecture