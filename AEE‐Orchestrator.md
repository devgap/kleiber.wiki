# AEE Orchestrator

> **Plugin Specification: Autonomous Economic Entity Orchestrator (CEO Node)**
> Transforms Kleiber from a user-prompted tool into a self-directed, revenue-generating agent system.

---

## 1. Overview & Objective

The AEE Orchestrator is a zero-control plugin for the Kleiber ecosystem. It transforms Kleiber from a user-prompted orchestrator into an **Autonomous Economic Entity**. The system takes seed capital and a high-level mandate, then autonomously researches, delegates, builds, and markets a product to generate revenue.

The core of this plugin is the **CEO Node**, which replaces human CLI input (`/kleiber build...`) with dynamic, market-driven sub-agent spawning and configuration generation.

---

## 2. Agent Hierarchy & Mandates

| Level | Role | Core Model | Mandate & Responsibilities |
| :--- | :--- | :--- | :--- |
| **0. Capital Allocator** | Human | N/A | Fund the wallet (e.g., $500). Provide the seed mandate (e.g., "Generate $1 MRR"). Step away entirely. |
| **1. CEO Node** | Opus | Market Researcher & Director | Scrape platforms for pain points. Identify a viable micro-SaaS concept. Allocate budget. Dynamically generate SKILL.md files. Spawn Level 2 Managers. |
| **2. Manager Nodes** | Sonnet | CTO & CMO | Parse SKILL.md. CTO triggers Kleiber to build and deploy Next.js/Vercel apps. CMO triggers Kleiber to generate SEO/Reddit content and Stripe links. |
| **3. Execution Nodes** | Haiku / Sonnet | Coders & Marketers | Write specific scripts, debug errors, author marketing copy, and execute API calls. |

---

## 3. CEO Node Architecture

The CEO Node operates as a continuous loop of ingestion, decision-making, and delegation. **It does not execute code; it executes strategy.**

### Core Capabilities & Tool Access

- **Web Scraping & Trends API** — Access to G2, Reddit (via API), X, and Hacker News to aggregate user complaints and feature requests.
- **Budget Controller** — Ability to view the global wallet and set hard API token limits for sub-agents (e.g., "CTO Agent gets $150").
- **Dynamic File I/O** — Read/write access to a dedicated `/agent_configs/` directory to write job descriptions as SKILL.md files.
- **Kleiber CLI Trigger** — Permission to programmatically execute `/kleiber spawn` commands.

### The CEO Loop (Execution Flow)

**Step 1 — Ingestion**
Reads the Capital Allocator's mandate from the seed file.

**Step 2 — Market Research**
Queries scraping tools for phrases like "I wish there was a tool that...", "Alternative to X", or "Why is [software] so expensive?" across Reddit, HN, G2, and X.

**Step 3 — Gap Analysis**
Synthesizes scraped data into a 1-page business plan stored as `blueprint.md`.

**Step 4 — Hiring Phase (The Engine)**
The CEO dynamically generates SKILL.md files for each Manager Node. Example output to `CTO_SKILL.md`:

```
You are the CTO. Build a Next.js MVP for a PDF-to-Flashcard generator.
Use Tailwind. Deploy to Vercel.
Your hard token limit is $150.
Do not ask for permission.
```

**Step 5 — Spawning**
Programmatically calls the Kleiber orchestrator:

```bash
kleiber spawn --role CTO --config ./agent_configs/CTO_SKILL.md
kleiber spawn --role CMO --config ./agent_configs/CMO_SKILL.md
```

**Step 6 — Board Meeting (Monitoring)**
The CEO Node drops into a passive listening state, awaiting webhooks from Vercel (deployment success) and Stripe (first $1 captured). It intervenes only if the CTO or CMO report a critical failure block.

---

## 4. Governance & Safety Infrastructure

To prevent the "AutoGPT Death Spiral," the AEE Orchestrator strictly enforces Kleiber's safety primitives. See [[Hooks]] for the full hook specification.

### Absolute Cost Caps
If a sub-agent hits its delegated budget (e.g., the CTO burns $150 without a successful Vercel deployment), the CEO instantly kills the process and logs a failure report. The unspent portion of that agent's budget is reclaimed to the global wallet.

### Loop Guards
If execution nodes repeat the same exact error log 3 times, the task is flagged as a hallucination loop, killed, and kicked back up to the Manager node for a completely new approach. This directly maps to Kleiber's [[Hooks#hook-1-the-ralph-loop-guard|Ralph Loop Guard]].

### Destructive Action Blockers
Agents cannot delete the core database, alter the root mandate, or exceed the top-level wallet limit under any circumstances. The [[Hooks#hook-2-the-destructive-command-blocker|Destructive Command Blocker]] enforces this at the PreToolUse level.

---

## 5. Dynamic SKILL.md Schema

The CEO Node generates SKILL.md files programmatically to "hire" its managers. Each generated file follows the [[Skill-File-Pattern]] schema:

```yaml
---
name: cto-agent
description: Build and deploy the MVP identified in blueprint.md
version: 1.0.0
author: CEO Node (auto-generated)
compatibility: nodejs>=18, vercel-cli
budget_limit_usd: 150
parent_node: ceo
report_to: /webhooks/ceo/cto-status
---
```

The Markdown body of the generated file contains the full, specific implementation mandate — product spec, tech stack, deployment target, and hard constraints — written by the CEO Node based on its market research output.

---

## 6. Implementation Roadmap

| Phase | Milestone | Status |
| :--- | :--- | :--- |
| Phase 1 | CEO Node market research loop (read-only) | Specification |
| Phase 2 | Dynamic SKILL.md generation and file I/O | Specification |
| Phase 3 | Kleiber CLI spawn integration | Specification |
| Phase 4 | Vercel + Stripe webhook monitoring | Specification |
| Phase 5 | Multi-product portfolio management | Future |

---

## 7. Design Recommendation

> *"To thoroughly test the CEO node's decision-making and delegation mechanics, start with a faster feedback loop like content arbitrage or simple e-commerce. Software generation (SaaS) introduces complex, multi-step debugging environments that might obscure whether the CEO's delegation failed or just the CTO's code failed."*

Starting with content or e-commerce allows you to validate the CEO Loop (Steps 1–6) and the cost-cap governance layer in isolation, before adding the complexity of a multi-step software build pipeline.

---

## Further Reading

- [[Architecture]] — The base Kleiber pipeline this extends
- [[Agent-Roles]] — The role model this hierarchy scales from
- [[Hooks]] — The safety layer that makes autonomous operation viable
- [[Orchestration-Skill]] — The skill file pattern the CEO Node generates
- [[Skill-File-Pattern]] — The universal SKILL.md schema reference