# Case Studies

Real-world projects built with Kleiber, showcasing how agent team orchestration scales across different creative and technical domains.

---

## Digital Studio with Creative Agents

**Domain:** Creative production & generative media

A multi-agent Digital Studio where Kleiber orchestrates a team of specialized creative agents — each responsible for a distinct part of the creative pipeline. The studio leverages Kleiber's role-based delegation and model routing to coordinate high-level creative direction with lower-level execution tasks.

### How Kleiber is used

- The **Architect agent** (Opus) defines the creative brief, sets the overall vision, and delegates work packages to specialist agents.
- **Engineer agents** (Sonnet) handle generative tasks: writing scripts, prompting image/video/audio generation APIs, and assembling media assets.
- **Validator agents** (Haiku) review outputs for consistency, brand alignment, and quality gate compliance before assets are finalized.
- Kleiber's **quality hooks** ensure each stage produces reviewable artifacts before proceeding, preventing runaway generation loops.

### Why Kleiber fits

Creative pipelines are inherently iterative and multi-step. Kleiber's delegate mode (the lead agent never produces artifacts directly) maps naturally onto a creative director / specialist workflow — keeping the high-level vision stable while enabling fast parallel execution at the production layer.

---

## Roblox Agent Game Builder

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

## Contributing Your Case Study

Are you building something with Kleiber? We'd love to feature it here. Open a [GitHub Discussion](https://github.com/devgap/kleiber/discussions) or submit a PR to the wiki with your use case.