# Orchestration Skill

> The model routing rules, quality gates, and error recovery mechanisms that govern Kleiber's behavior.

---

## Overview

The Orchestration Skill is the central configuration layer of Kleiber. It defines how work flows between agents, what quality standards must be met at each stage, and how the system recovers from failure.

It is implemented as a Claude Code skill file following the [[Skill-File-Pattern]], which means it can be versioned, extended, and shared across teams.

---

## Model Routing Rules

Kleiber's routing is deterministic — tasks are assigned based on type, not on runtime inference. This predictability is a feature, not a limitation.

### Routing Decision Tree

**Step 1: Is this a design, architecture, or security decision?**
→ YES: Route to Architect (Opus)
→ NO: Continue

**Step 2: Is this a UI/frontend implementation task?**
→ YES: Route to Frontend Engineer (Sonnet)
→ NO: Continue

**Step 3: Is this a backend/API/database implementation task?**
→ YES: Route to Backend Engineer (Sonnet)
→ NO: Continue

**Step 4: Is this a validation, testing, or linting task?**
→ YES: Route to Validator (Haiku)
→ NO: Continue

**Step 5: Is this a documentation or changelog task?**
→ YES: Route to Scribe (Haiku)

### Key Routing Constraints

- The Architect **never** executes implementation tasks directly, even if it detects an obvious fix
- Engineers **never** run tests or write documentation — they pass outputs to Validator and Scribe
- Haiku agents **never** make architectural decisions — they escalate ambiguous cases to Architect

---

## Quality Gates

Quality gates are enforced by the 5 lifecycle hooks. See [[Hooks]] for full details. Here is the gate sequence:

### Gate 1: Pre-Execution Safety
- **Hook:** Destructive Command Blocker
- **Checks:** No dangerous shell commands will be executed
- **On fail:** Command blocked, error returned to agent

### Gate 2: Loop Detection
- **Hook:** Ralph Loop Guard
- **Checks:** Agent has not repeated the same error 3+ times
- **On fail:** Execution halted, escalated to human review

### Gate 3: Post-Implementation Type Safety
- **Hook:** Post-Edit Type Checker
- **Checks:** All .ts/.tsx files pass TypeScript type checking
- **On fail:** Error returned to Engineer agent for fix

### Gate 4: Completion Sign-Off
- **Hook:** Task Completion Blocker
- **Checks:** Validator has run tests and confirmed all pass
- **On fail:** Task remains open, Validator output returned to Engineer

### Gate 5: Documentation Integrity
- **Hook:** Brand Drift Detector
- **Checks:** Documentation output does not contradict brand guidelines
- **On fail:** Flagged content routed to Scribe for correction

---

## Error Recovery

### Level 1: Agent Self-Correction
When an error occurs, the agent is first given the error output and asked to self-correct. This handles the majority of simple syntax errors, missing imports, and misunderstood requirements.

Maximum self-correction attempts: **2**

### Level 2: Escalation to Architect
If an agent fails to self-correct within 2 attempts, the error is escalated to the Architect. The Architect reviews the original task specification and the error pattern, then either:
- Rewrites the task package with clearer constraints
- Splits the task into smaller sub-tasks
- Identifies a systemic issue and flags for human review

### Level 3: Human Review
If the Architect's revised task still results in failure after 2 more attempts, Kleiber halts the pipeline and surfaces the full error context to the human operator. The session is preserved so work can resume once the issue is resolved.

### The Ralph Loop Guard
The Ralph Loop Guard (Hook 1) operates in parallel with the level-based recovery system. It provides an emergency brake: if the same specific error appears 3 or more times within a session — regardless of recovery attempts — execution halts immediately.

This prevents edge cases where the escalation chain itself gets stuck in a loop.

---

## Configuring the Skill

The Orchestration Skill can be customized by editing the `SKILL.md` file in the Kleiber plugin directory. Key configuration points:

| Config Key | Default | Description |
| :--- | :--- | :--- |
| `max_self_correction_attempts` | 2 | Times an agent tries to fix its own error |
| `ralph_loop_threshold` | 3 | Identical errors before loop guard triggers |
| `blocked_commands` | See defaults | List of shell commands that are always blocked |
| `type_check_extensions` | .ts, .tsx | File extensions that trigger post-edit type checking |
| `brand_drift_check` | true | Whether to run brand drift detection on docs |

---

## Further Reading

- [[Agent-Roles]] — The roles that the routing rules govern
- [[Hooks]] — The lifecycle hooks that enforce quality gates
- [[Architecture]] — The full pipeline these rules operate within