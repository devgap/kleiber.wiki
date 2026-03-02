# Skill File Pattern

> An appendix to the Kleiber documentation covering the universal SKILL.md structure and LLM-specific implementation nuances.

---

## 1. Introduction

The **skill file pattern** represents a significant evolution in orchestrating Large Language Models (LLMs), moving from monolithic prompts to a modular, reusable, and interoperable system. This pattern packages instructions, metadata, and resources into a standardized directory structure, with a central SKILL.md file at its core.

This approach allows AI agents to dynamically discover and execute complex tasks, mirroring the "stored program" concept that has powered computing for decades. Just as the Jacquard Loom used punch cards to weave intricate patterns, modern AI agents use skill files to execute sophisticated digital workflows across diverse LLM backends.

---

## 2. The Universal SKILL.md Structure

At its heart, the skill file pattern relies on a SKILL.md file that combines **YAML frontmatter** for metadata with a **Markdown body** for instructions.

### 2.1. YAML Frontmatter: The Skill's "Header"

The frontmatter acts as a lightweight header, allowing an agent to quickly understand a skill's purpose without loading the entire instruction set. This enables **progressive disclosure** — an agent first discovers skills, then activates them as needed.

| Field | Requirement | Description |
| :--- | :--- | :--- |
| name | Required | A unique, lowercase, hyphenated identifier (e.g., pdf-text-extractor). Must match the skill directory name. |
| description | Required | A concise summary of what the skill does and when to use it. Primary trigger for agent activation. |
| version | Optional | Semantic version of the skill (e.g., 1.2.0). |
| author | Optional | The name or entity that created the skill. |
| compatibility | Optional | Lists dependencies or environmental requirements (e.g., python>=3.9, requires:pdftools). |

### 2.2. Markdown Body: The Skill's "Logic"

The body contains the detailed instructions the agent will follow upon activation. Best practices converge on a clear, section-based format with **When to Use**, **Instructions**, and **Example** sections.

---

## 3. LLM-Specific Implementations

While SKILL.md provides a universal foundation, the optimal syntax for instructions varies based on the target LLM's training and architecture.

### 3.1. Claude (Anthropic): The Structuralist

Claude models are highly sensitive to document structure and benefit from explicit **XML-style tags** to delineate instructions, examples, and context. This minimizes ambiguity and "instruction drift" in complex, multi-turn conversations.

**Key syntax tags:**
- `<system_instructions>` — Overarching behavioral guidelines that persist throughout the conversation.
- `<skill_definition>` — Wraps the entire skill logic, clearly separating it from user input.
- `<example>` — Few-shot examples with `<user_input>` and `<agent_response>` child tags.

### 3.2. GPT (OpenAI): The Conversationalist

GPT models excel with clear, conversational instructions formatted with standard Markdown. They respond well to role-playing and explicit constraint-setting.

**Key syntax patterns:**
- `# Role:` — Define the agent's persona at the very beginning.
- `## Constraints:` — A bulleted list of negative constraints (e.g., DO NOT use deprecated libraries.).
- `## Workflow:` — A numbered list detailing the step-by-step process.

### 3.3. Gemini (Google): The Context Processor

Gemini's strength lies in its large context window and "needle-in-a-haystack" retrieval. Structure information with clear Markdown anchors the model can easily reference.

**Key syntax patterns:**
- `GEMINI_SYSTEM_MD` — Many tools leveraging Gemini load a system prompt from a dedicated Markdown file via this parameter.
- **Code blocks for data** — Use fenced code blocks with language identifiers (json, csv) to separate data cleanly from instructions.
- **Anchors and references** — Use clear headings (e.g., `## Reference Document`) that instructions refer back to explicitly.

### 3.4. Grok (xAI): The Realist

Grok is designed for directness and access to real-time information. It performs best with concise, unambiguous instructions and is less responsive to elaborate role-playing.

**Key syntax patterns:**
- **Directives** — Use imperative verbs and short sentences. Instead of "Can you find...", use "Find and report...".
- **Markdown tables** — Grok excels at parsing and generating structured table output.
- **Avoid ambiguity** — State the goal directly in the opening line.

---

## 4. Kleiber: A Case Study in Multi-Agent Orchestration

The **Kleiber** framework, developed by DevGap, exemplifies the advanced application of the skill file pattern for production-ready agent team orchestration within Claude Code environments. Kleiber addresses critical challenges in multi-agent systems such as preventing infinite loops, enforcing quality gates, and optimizing model routing.

### 4.1. Core Capabilities

| Capability | Description |
| :--- | :--- |
| **Specialized Agents** | Architect (Opus), Frontend/Backend Engineers (Sonnet), Validator (Haiku), Scribe (Haiku) |
| **Model Routing** | Dynamically assigns tasks to the most cost-effective and capable model |
| **Quality Gates** | Enforces code quality through 5 lifecycle hooks |
| **Loop Prevention** | Detects and mitigates "Ralph Loops" (agents repeatedly making the same error) |
| **Destructive Command Blocking** | Prevents critical system commands (e.g., rm -rf, git push --force) |
| **Post-Edit Type Checking** | Ensures code integrity after modifications |

### 4.2. Orchestration Flow

Kleiber operates by defining a clear workflow for agent collaboration, ensuring that each agent contributes optimally while adhering to predefined quality standards. This is achieved through a combination of explicit skill definitions, model routing strategies, and robust lifecycle hooks.

See [[Architecture]], [[Agent-Roles]], [[Hooks]], and [[Orchestration-Skill]] for full details.

---

## References

1. Zebbern. (2026). *Agent Skills Creation Guide*. GitHub.
2. Anthropic. (2025). *Structuring Prompts with XML*. Anthropic Developer Docs.
3. OpenAI. (2025). *GPT-4 System Prompt Best Practices*. OpenAI API Documentation.
4. Google AI. (2025). *Designing Prompts for Gemini*. Google AI for Developers.
5. DevGap. (2026). *Kleiber: Production-ready agent team orchestration for Claude Code*. GitHub.