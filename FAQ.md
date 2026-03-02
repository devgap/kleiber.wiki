# FAQ

> Frequently asked questions about Kleiber.

---

## General

### What is Kleiber?

Kleiber is an opinionated orchestration plugin for Claude Code that adds structured roles, model routing, and quality gates on top of Anthropic's native agent teams feature. It turns experimental multi-agent capabilities into a production-ready engineering pipeline.

### Why "Kleiber"?

Named after Carlos Kleiber, one of the greatest conductors of the 20th century. His defining characteristic wasn't dominance — it was clarity. Every musician in his orchestra knew exactly what to do, when to do it, and at what tempo. Kleiber the plugin aims to do the same for AI agent teams.

### Is Kleiber open source?

Yes. The plugin is available on GitHub at [github.com/devgap/kleiber](https://github.com/devgap/kleiber) and installable directly from the Claude Code marketplace.

### Who built Kleiber?

Kleiber was built by [DevGap](https://devgap.co), a team specializing in moving agentic AI from whiteboard to production. It was developed by Koen Van Lysebetten, an AI Technology Architect with over a decade of enterprise IT experience.

---

## Installation & Setup

### How do I install Kleiber?

```bash
# Step 1: Enable agent teams (required)
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1

# Step 2: Add to marketplace
/plugin marketplace add devgap/kleiber

# Step 3: Install
/plugin install kleiber@kleiber-marketplace
```

### What are the prerequisites?

- Claude Code with the experimental agent teams feature enabled
- The environment variable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` must be set before starting your Claude Code session

### How do I run Kleiber after installation?

```
/kleiber Build [your feature description]
```

Replace `[your feature description]` with a plain-English description of what you want to build.

---

## Agents & Models

### Can I change which model each agent uses?

The model assignments are intentionally opinionated — they reflect a carefully considered balance of cost and capability. That said, the [[Orchestration-Skill]] file can be edited to override model assignments if you have specific requirements or API access constraints.

### Why does the Architect never write code?

This is the "Delegate Mode" constraint, and it's one of the most important design decisions in Kleiber. When a high-capability model like Opus writes code directly, it creates tight coupling between architectural decisions and implementation details. Separating them means the Architect can reason purely about design while Engineers focus purely on execution. It also prevents Opus from being consumed by routine implementation work.

### Can I add more agent roles?

Yes. The skill file architecture supports adding custom agent definitions. See the [[Skill-File-Pattern]] page for how to structure custom skill files.

### What happens if an agent gets confused about its role?

The system prompt for each agent explicitly defines its scope and constraints. However, if role drift occurs, the quality hooks will catch the symptom: an Architect trying to write code will be caught by the task completion blocker when the Validator finds untested output.

---

## Quality & Safety

### What is a "Ralph Loop"?

A Ralph Loop is when an agent encounters an error and keeps retrying the exact same approach, generating the same error output repeatedly. Without intervention, this can run indefinitely, consuming tokens and producing nothing useful.

Kleiber's Ralph Loop Guard detects when the same error has occurred 3 or more times in a row and halts execution before costs spiral.

### What commands does the Destructive Command Blocker intercept?

The default blocklist includes: `rm -rf`, `git push --force`, `DROP TABLE`, `TRUNCATE`, `chmod 777`, and commands targeting system paths (`/etc`, `/root`, `/usr`). The list is configurable in the Orchestration Skill file.

### Can Kleiber accidentally delete my code?

The Destructive Command Blocker is specifically designed to prevent this. It fires at the `PreToolUse` stage, meaning blocked commands never reach the terminal. That said, Kleiber is a tool that assists with code changes — you should always use version control.

### Does Kleiber modify production systems?

Kleiber operates within your local development environment and Claude Code session. It does not have inherent access to production systems unless your development environment is connected to them.

---

## Cost & Performance

### Does Kleiber cost more than running Claude Code without it?

In most cases, no — and often it costs less. By routing validation and documentation tasks to Haiku instead of Sonnet or Opus, Kleiber significantly reduces the token cost of tasks that don't require heavy reasoning. The Architect (Opus) is only used for genuine architectural decisions.

### How does model routing affect speed?

Haiku is significantly faster than Sonnet and Opus. Since Kleiber routes validation and documentation to Haiku, these phases of the pipeline complete faster than they would with a single-model setup.

---

## Troubleshooting

### Kleiber isn't triggering on my request. Why?

Check that `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` is set in your environment. The agent teams feature is experimental and requires this flag to be active.

### An agent is stuck. What do I do?

If the Ralph Loop Guard hasn't triggered automatically, you can manually interrupt the session and describe the sticking point. The Architect can then reframe the task with clearer constraints.

### The type checker is flagging errors I didn't introduce.

The Post-Edit Type Checker fires after every write to a .ts/.tsx file. If it's catching pre-existing errors in the codebase, you may want to run a full type check before starting a Kleiber session to establish a clean baseline.

---

## Contributing

### How can I contribute to Kleiber?

See the [Contributing Guide](https://github.com/devgap/kleiber/blob/main/CONTRIBUTING.md) on GitHub. Bug reports, feature requests, and pull requests are all welcome.

### How do I report a bug?

Open an issue on the [GitHub repository](https://github.com/devgap/kleiber/issues) with a description of the behavior, the command that triggered it, and the relevant session output.