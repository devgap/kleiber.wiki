# Orchestration Skill
![A_kleiber_orchestration_skill_is_a_structured_mark_delpmaspu](https://github.com/user-attachments/assets/eacb344e-28c1-4975-a208-fe35bb4f13d9)


> The skill file specification that configures Kleiber's agent pipeline inside Claude Code.

## Overview

A Kleiber orchestration skill is a structured markdown file that Claude Code loads as a custom skill. It is the single source of truth for how the agent pipeline behaves in a given project: which agents are active, what models they use, which hooks are enabled, how tasks are routed, and what quality gates must pass before work is considered done.

The skill file is not a configuration file in the traditional sense — it is a **prompt-level specification**. Claude Code reads it as context at session start, and the Architect agent enforces its rules through every subsequent interaction. Changing the skill file changes the behavior of the entire pipeline.

---

## File Location and Naming

By convention, the orchestration skill file lives at the root of the project:

```
.kleiber/
  orchestration.md
```

The `.kleiber/` directory may also contain supplementary files (role-specific prompt fragments, blocklist extensions, custom hook configurations), but `orchestration.md` is the required entry point.

---

## Skill File Structure

A complete orchestration skill file has six sections. All sections are required unless marked optional.

### 1. Project Context

```markdown
## Project Context

**Name:** [Project name]
**Stack:** [Primary languages and frameworks]
**Repo structure:** [Monorepo / single-package / multi-service]
**Description:** [One paragraph — what the project does and what "done" means]
```

This section gives the Architect agent the context it needs to make routing decisions. Without a clear description of the project, the Architect cannot distinguish between tasks that belong to the Frontend Engineer and tasks that belong to the Backend Engineer.

---

### 2. Agent Roster

```markdown
## Agent Roster

| Role | Model | Active |
|---|---|---|
| Architect | claude-opus-4-5 | yes |
| Frontend Engineer | claude-sonnet-4-5 | yes |
| Backend Engineer | claude-sonnet-4-5 | yes |
| Validator | claude-haiku-4-5 | yes |
| Scribe | claude-haiku-4-5 | yes |
```

This section declares which agents are active for this project and which model version each uses. Projects that have no frontend (e.g., a pure API service) can set the Frontend Engineer to `no`. The Architect and Validator cannot be disabled — they are required for the pipeline to function.

Model versions should be pinned. Using `latest` aliases risks silent behavior changes when Claude releases new model versions.

---

### 3. Hook Configuration

```markdown
## Hooks

| Hook | Enabled | Config |
|---|---|---|
| Ralph Loop Guard | yes | threshold: 3 |
| Destructive Command Blocker | yes | blocklist: default |
| Post-Edit Type Checker | yes | targets: .ts, .tsx |
| Task Completion Blocker | yes | requires: validator-signoff |
| Brand Drift Detector | yes | docs: README.md, /docs |
```

Each hook can be independently enabled or disabled. The `Config` column accepts key-value overrides for the defaults defined in the [Hooks](Hooks) specification.

**Overrides supported per hook:**

- **Ralph Loop Guard** — `threshold` (integer, default `3`): number of identical consecutive errors before halt.
- **Destructive Command Blocker** — `blocklist` (`default` | path to custom blocklist file): use the built-in list or extend it with project-specific patterns.
- **Post-Edit Type Checker** — `targets` (comma-separated glob patterns): file types to type-check on write.
- **Task Completion Blocker** — `requires` (`validator-signoff` | `tests-pass` | `both`): sign-off mode.
- **Brand Drift Detector** — `docs` (comma-separated paths or globs): which files trigger the drift check.

Disabling the Ralph Loop Guard or Destructive Command Blocker is strongly discouraged in any production context. These two hooks are the primary safety boundaries for autonomous sessions.

---

### 4. Routing Rules

```markdown
## Routing Rules

- Tasks touching `/src/components` or `/src/pages` → Frontend Engineer
- Tasks touching `/src/api`, `/src/db`, `/src/lib` → Backend Engineer
- Tasks touching both → Backend Engineer leads; Frontend Engineer handles UI slice
- All completed tasks → Validator before close
- All closed tasks → Scribe for documentation
```

Routing rules are plain-language instructions for the Architect agent. They map file paths, feature areas, or task types to specific engineer agents. The Architect reads these rules when building its task manifest and uses them to assign each sub-task.

Rules are evaluated in order. The first matching rule wins. A catch-all rule at the end is recommended:

```markdown
- All other tasks → Backend Engineer (default)
```

---

### 5. Quality Gate Checklist (Optional)

```markdown
## Quality Gate Checklist

Before a task can be marked complete, the Validator must confirm:
- [ ] All unit tests pass (`npm test`)
- [ ] TypeScript compiles without errors (`tsc --noEmit`)
- [ ] No new ESLint errors introduced
- [ ] No hardcoded secrets or API keys in diff
```

This section extends the default Task Completion Blocker with project-specific checks. Items are passed verbatim to the Validator agent as its sign-off checklist. If any item is unchecked, the Validator withholds sign-off.

Projects with strict compliance requirements can add regulatory or security checks here. This is the correct extension point — it keeps compliance logic in the skill file rather than scattered across agent prompts.

---

### 6. Brand and Documentation Rules (Optional)

```markdown
## Brand and Documentation Rules

- Project name is always "Kleiber" — never "kleiber", "KLEIBER", or "Claude Kleiber"
- Describe the Architect as a "conductor", not a "manager" or "orchestrator"
- Do not describe model costs in absolute dollar figures — use relative tiers (High / Medium / Low)
- Changelog format: Keep a Changelog (https://keepachangelog.com)
```

These rules feed directly into the Brand Drift Detector. Any documentation the Scribe produces is checked against these constraints. If a violation is found, the passage is flagged and routed for human review before commit.

---

## Complete Example

Below is a minimal but complete `orchestration.md` for a Next.js SaaS project:

```markdown
## Project Context

**Name:** Acme Dashboard
**Stack:** Next.js 14, TypeScript, Prisma, PostgreSQL, Tailwind CSS
**Repo structure:** Single-package
**Description:** A B2B analytics dashboard. "Done" means a feature is accessible via the UI, persisted to the database, and covered by at least one integration test.

## Agent Roster

| Role | Model | Active |
|---|---|---|
| Architect | claude-opus-4-5 | yes |
| Frontend Engineer | claude-sonnet-4-5 | yes |
| Backend Engineer | claude-sonnet-4-5 | yes |
| Validator | claude-haiku-4-5 | yes |
| Scribe | claude-haiku-4-5 | yes |

## Hooks

| Hook | Enabled | Config |
|---|---|---|
| Ralph Loop Guard | yes | threshold: 3 |
| Destructive Command Blocker | yes | blocklist: default |
| Post-Edit Type Checker | yes | targets: .ts, .tsx |
| Task Completion Blocker | yes | requires: both |
| Brand Drift Detector | yes | docs: README.md, /docs |

## Routing Rules

- Tasks in `/src/components` or `/src/app` (UI) → Frontend Engineer
- Tasks in `/src/server`, `/prisma`, `/src/lib` → Backend Engineer
- Tasks touching both → Backend Engineer leads, Frontend Engineer handles component slice
- All completed tasks → Validator before close
- All closed tasks → Scribe for documentation
- All other tasks → Backend Engineer (default)

## Quality Gate Checklist

- [ ] All unit tests pass (`npm test`)
- [ ] TypeScript compiles without errors (`tsc --noEmit`)
- [ ] No new ESLint errors (`npm run lint`)
- [ ] No hardcoded secrets or API keys in diff
- [ ] New API routes have at least one integration test

## Brand and Documentation Rules

- Product name is "Acme Dashboard" — not "Acme" alone or "acme-dashboard"
- Changelog format: Keep a Changelog
- Do not describe implementation details of third-party APIs in public docs
```

---

## Skill File Validation

When Kleiber loads an orchestration skill file at session start, the Architect performs a brief self-check:

1. **Required sections present** — Project Context, Agent Roster, and Hooks must all exist.
2. **No disabled required agents** — Architect and Validator cannot be set to `no`.
3. **Routing rules have a catch-all** — The Architect will warn if no default routing rule exists.
4. **Hook config values are valid types** — Threshold must be an integer ≥ 2; targets must be valid glob patterns.

Validation failures surface as a structured error message before any task work begins, preventing silent misconfiguration from propagating through a session.

---

## Further Reading

- [Architecture](Architecture) — How the pipeline the skill file configures actually works
- [Agent-Roles](Agent-Roles) — The 5 roles and their model assignments
- [Hooks](Hooks) — Full specification for each hook and its default behavior
- [Skill-File-Pattern](Skill-File-Pattern) — Reusable templates and patterns for common project types