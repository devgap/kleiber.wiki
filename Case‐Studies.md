# Case Studies

> Real-world projects built with Kleiber, showcasing how agent team orchestration scales across different creative and technical domains.

---

## In the Builder's Own Words

*The following is an account from Koen Van Lysebetten, CEO of DevGap and the creator of Kleiber, originally published as a Substack deep-dive.*

---

Anthropic recently shipped native agent teams inside Claude Code. It was a massive leap forward for autonomous development. But if you have spent more than a decade architecting IT systems in regulated enterprise environments like I have, you know the uncomfortable truth:

**Raw autonomy without governance is a liability.**

When you let experimental agents loose on a codebase without an opinionated orchestration layer, things break. Agents get stuck in infinite error loops. They run your most expensive models for trivial documentation tasks. Occasionally, a hallucinating agent tries to execute `git push --force` or `rm -rf` directly in your terminal.

That is why my team at DevGap built Kleiber.

Named after the legendary conductor Carlos Kleiber—famous for flawless coordination and absolute control—Kleiber is an opinionated orchestration plugin for Claude Code. It doesn't just spawn agents; it disciplines them.

---

## Case Study 1: Digital Studio with Creative Agents

**Domain:** Creative production & generative media

A multi-agent Digital Studio where Kleiber orchestrates a team of specialized creative agents — each responsible for a distinct part of the creative pipeline. The studio leverages Kleiber's role-based delegation and model routing to coordinate high-level creative direction with lower-level execution tasks.

### How Kleiber is used

- The **Architect agent** (Opus) defines the creative brief, sets the overall vision, and delegates work packages to specialist agents.
- **Engineer agents** (Sonnet) handle generative tasks: writing scripts, prompting image/video/audio generation APIs, and assembling media assets.
- **Validator agents** (Haiku) review outputs for consistency, brand alignment, and quality gate compliance before assets are finalized.
- Kleiber's **quality hooks** ensure each stage produces reviewable artifacts before proceeding, preventing runaway generation loops.

### Why Kleiber fits

Creative pipelines are inherently iterative and multi-step. Kleiber's delegate mode — the lead agent never produces artifacts directly — maps naturally onto a creative director / specialist workflow, keeping the high-level vision stable while enabling fast parallel execution at the production layer.

---

## Case Study 2: Roblox Agent Game Builder

**Domain:** Game development & procedural content generation

An agent pipeline that designs, scripts, and assembles Roblox game experiences autonomously. Kleiber coordinates agents that handle game design decisions, Lua scripting, asset placement, and playtesting validation — turning a high-level game concept into a playable Roblox world.

### How Kleiber is used

- The **Architect agent** (Opus) interprets the game concept, defines the world structure, gameplay loops, and breaks the build into scoped tasks.
- **Engineer agents** (Sonnet) write Lua scripts, configure game objects, define terrain, and implement mechanics via the Roblox API.
- **Validator agents** (Haiku) run static analysis on scripts, check for syntax errors, verify game logic consistency, and flag potential exploits or performance issues.
- Kleiber's **loop detection hook** is especially valuable here — catching runaway script generation or circular dependency chains early.

### Why Kleiber fits

Game building with agents is prone to scope creep and cascading errors. Kleiber's structured pipeline — with explicit handoffs, quality gates, and a coordinating lead that never goes off-script — keeps the build focused and verifiable at every step.

---

## The Architecture Behind Both Cases

Both projects rely on the same core Kleiber mechanisms:

**1. The "Cheapest-Reliable" Routing Protocol** — Tasks are dynamically assigned to the cheapest model that can reliably complete them. The Architect (Opus) coordinates and never produces artifacts directly. Engineers (Sonnet) do the heavy implementation lifting. Validators and Scribes (Haiku) handle formulaic QA and documentation at minimal cost.

**2. The Five Quality Gates** — Every stage of the pipeline is wrapped in lifecycle hooks that prevent destructive commands, detect infinite loops, enforce type checking, block premature task completion, and catch brand drift in documentation.

**3. The Era of the Conductor** — The future of software engineering isn't a single "god model" writing your entire app. It is a swarm of highly specialized, inexpensive agents working in parallel. But swarms need a conductor. They need routing, constraints, and quality gates. Kleiber is that conductor.

---

## Contributing Your Case Study

Are you building something with Kleiber? We'd love to feature it here. Open a [GitHub Discussion](https://github.com/devgap/kleiber/discussions) or submit a PR to the wiki with your use case.