<img width="1024" height="1536" alt="ChatGPT Image Feb 16, 2026, 04_44_15 PM" src="https://github.com/user-attachments/assets/163bb072-cf86-4e1f-bafb-d0f6f9223126" /># Kleiber Wiki

Welcome to the Kleiber plugin documentation. Kleiber provides opinionated agent team orchestration for Claude Code.

## Quick Start

1. Enable agent teams: `export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
2. Install: `/plugin marketplace add devgap/kleiber` then `/plugin install kleiber@kleiber-marketplace`
3. Run: `/kleiber Build [your feature description]`

## Documentation

- [[Architecture]] — How Kleiber orchestrates agent teams
- [[Agent Roles]] — The 5 pre-configured agent roles and their model routing
- [[Hooks]] — The 5 quality hooks and how they work
- [[Orchestration Skill]] — Model routing rules, quality gates, and error recovery
- [[FAQ]] — Frequently asked questions
- [[Case-Studies]] — Real-world projects built with Kleiber
- [[Skill-File-Pattern]] — The universal SKILL.md structure and LLM-specific syntax guide
- [[AEE-Orchestrator]] — Plugin spec: autonomous revenue-generating CEO Node

## Key Concepts

**Agent Teams**: Claude Code's native multi-agent feature. Kleiber adds structured roles and quality gates on top.

**Delegate Mode**: The lead agent coordinates only — it never writes code directly. Engineers do the implementation.

**Model Routing**: Opus handles architecture and review. Sonnet handles implementation. Haiku handles validation and docs. Always the cheapest model that can reliably do the job.

**Quality Hooks**: 5 hooks enforce tests, types, safety, and loop detection at every stage of the pipeline.

## Links

- [GitHub Repository](https://github.com/devgap/kleiber)
- [DevGap](https://devgap.co)
- [Contributing Guide](https://github.com/devgap/kleiber/blob/main/CONTRIBUTING.md)