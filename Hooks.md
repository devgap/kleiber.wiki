# Hooks Kleiber Claude Code

### > The 5 lifecycle hooks that enforce quality gates across the Kleiber agent pipeline.

![Create_image_ooksthe_5_lifecycle_hooks_that_enforc_delpmaspu](https://github.com/user-attachments/assets/338d0395-678b-4212-83e3-f952b8cd54b8)

---

## Overview

Autonomy is great until an agent breaks production. Kleiber wraps the Claude Code environment in **5 strict lifecycle hooks** that act as enterprise-grade quality gates. Each hook fires at a specific point in the pipeline and can block, redirect, or halt execution.

These hooks are the enforcement layer that makes Kleiber production-ready.

---

## Hook 1: The Ralph Loop Guard
![Hook_1_the_ralph_wiggum_simpson_loop_guardtype_pre_e81847f435](https://github.com/user-attachments/assets/96ef42c4-bfe4-4b0f-9549-a1cbd6c2d39a)


**Type:** PreToolUse / Session Monitor
**Trigger:** Any tool call by any agent

Detects when an agent is repeating the exact same error three or more times in a row — a pattern named the "Ralph Loop" after the tendency of unconstrained agents to spin in place.

When triggered, it halts the current agent's execution, surfaces the repeated error to the session log, and flags the task for human review rather than allowing infinite retries.

**Why it matters:** Without loop detection, a hallucinating agent can consume thousands of tokens retrying the same broken operation. This hook caps that cost and prevents the codebase from accumulating cascading bad changes.

---

## Hook 2: The Destructive Command Blocker

**Type:** PreToolUse
**Trigger:** Any shell or bash tool call

Intercepts and blocks a predefined list of dangerous commands *before* they are executed. The default blocklist includes:

- `rm -rf` and variants
- `git push --force`
- `DROP TABLE` and destructive SQL
- `chmod 777` and insecure permission changes
- Any command targeting `/etc`, `/root`, or system paths

The hook fires at the `PreToolUse` stage — the command never reaches the terminal.

**Why it matters:** Hallucinating agents do occasionally generate destructive commands. In an automated pipeline without human review on every step, this hook is the last line of defense before irreversible damage.

---

## Hook 3: Post-Edit Type Checker

**Type:** PostToolUse
**Trigger:** Any file write to a `.ts` or `.tsx` file

Automatically runs type-checking on every TypeScript file immediately after it is written by an Engineer agent. If the type check fails, the error is logged to the agent's context, the agent is instructed to fix the type error before proceeding, and the task cannot be marked complete until the file passes.

**Why it matters:** Agents frequently hallucinate imports, incorrect types, or non-existent APIs. Catching these immediately after each edit — rather than at build time — prevents a single bad import from cascading into 50 downstream errors.

---

## Hook 4: Task Completion Blocker

**Type:** PostToolUse / Stop hook
**Trigger:** Any agent attempting to mark a task as "done" or complete

Prevents an implementation agent from closing a task unless the Validator agent (Haiku) has explicitly confirmed that all associated tests pass. The gate checks unit test results from the Validator, type-check status from Hook 3, and any pending items in the task's quality checklist.

**Why it matters:** Without this gate, Engineer agents have a well-documented tendency to declare tasks "complete" when they are merely syntactically valid. The Validator agent's sign-off is mandatory before any task closes.

---

## Hook 5: Brand Drift Detector

**Type:** PostToolUse
**Trigger:** Any write to `README.md`, documentation files, or markdown content

Monitors documentation output for language that contradicts the project's established brand positioning, messaging guidelines, or technical claims. If drift is detected, it flags the specific passage, adds a review comment to the output, and routes the content to the Scribe agent for correction.

**Why it matters:** As Generative Engine Optimization (GEO) becomes critical for AI-assisted discovery, documentation accuracy is a business asset. This hook ensures the AI swarm actively defends brand integrity while it builds.

---

## Hook Summary Table

| Hook | Type | Trigger | Action on Failure |
| :--- | :--- | :--- | :--- |
| Ralph Loop Guard | PreToolUse | Repeated identical error (3×) | Halt + escalate to human |
| Destructive Command Blocker | PreToolUse | Dangerous shell command | Block — command never executes |
| Post-Edit Type Checker | PostToolUse | Write to .ts/.tsx | Block completion, return error to agent |
| Task Completion Blocker | Stop hook | Agent marks task done | Block — requires Validator sign-off |
| Brand Drift Detector | PostToolUse | Write to docs/README | Flag + route to Scribe for correction |

---

## Hooks in the AEE Orchestrator

When Kleiber operates as an [[AEE-Orchestrator]], hooks take on additional importance. The CEO Node's sub-agents run without human oversight by design, making the hook layer the primary safety boundary. The Ralph Loop Guard and Destructive Command Blocker are especially critical in autonomous mode — they prevent runaway API spend and irreversible system changes across multi-hour unattended sessions.

---

## Further Reading

- [[Architecture]] — How the full pipeline works
- [[Agent-Roles]] — Which agents are subject to which hooks
- [[Orchestration-Skill]] — The skill file that configures hook behavior
- [[AEE-Orchestrator]] — The autonomous extension where hooks serve as the primary safety layer