# Agent Skills

### Concept

Skills are instruction documents that an LLM can read, designed specifically to extend AI agents with domain-specific expertise and complex workflows. Claude can automatically detect and load relevant skills as needed based on the current task.

Simply put, skills are packaged Markdown prompts—but not ordinary prompts. They are behavior units designed for long-term use by agents, intended to be selectively loaded and applied in appropriate task contexts.

### Background

The introduction of Agent Skills marks a step toward industrial standardization of agents. At its core, however, this is not a fundamentally new invention, but the natural result of long-term engineering evolution.

Looking back at the evolution of agents: early agents were entirely prompt-based; later, tool / function calling was introduced, enabling agents to invoke external capabilities; then came MCP, which provided a more systematic way to connect context and tools. Along this path, the emergence of skills is almost inevitable.

A prompt is essentially a one-off piece of input text. For developers, this means repeatedly rewriting prompts; for models, it means having no understanding of when a prompt should be used, or how different prompts relate to each other.

With the introduction of tools, agents gained interfaces to external capabilities. However, tools only answer the question of “what can be done.” The logic of “how it should be done, and under what conditions” still ends up embedded back into prompts.

As agents begin to handle longer-term and more complex tasks, concerns shift toward capability reuse, memory management, and behavioral stability. At this point, approaches such as stacking many specialized agents or continuously expanding a single general-purpose agent become increasingly messy from an engineering perspective.

At its core, Agent Skills extract these domain-specific behaviors—previously scattered across prompts and agent logic—and modularize them into clear, reusable capability units.

## Components

```Plain
.claude/
└── skills/
    ├── SKILL.md   
    ├── references/        
    ├── scripts/                          
```

#### 1. SKILL.md

`SKILL.md` is the core definition file of a Skill and is required. Each Skill is described through a single `SKILL.md` file, which contains essential metadata (such as name and purpose) as well as detailed execution instructions. It is the foundation for a Skill to be discovered and used.

#### 2. references

When a Skill becomes specialized, rule-heavy, or constrained by real-world requirements, `SKILL.md` alone is often insufficient—or becomes overly bloated if everything is placed there. This is where `references` come in.

Typical contents include:

- Links to or excerpts from official documentation (API specs, industry standards)
- Internal design documents (why the Skill is designed this way)
- Business rules and constraints

#### 3. scripts

When a Skill needs to perform deterministic and reusable operations, it can be accompanied by `scripts`: executable scripts that Claude can invoke directly via `bash`.

Scripts are commonly used for:

- Data and file processing (download, conversion, cleaning, batch modification)
- Invoking CLI tools or system commands (git, curl, ffmpeg, python, etc.)
- Environment checks and one-click workflows (dependency checks, build, test, deploy)
- Producing stable outputs or reports (JSON, CSV, logs, diffs, etc.)

## Difference Between references and scripts

The key difference between `references` and `scripts` lies in **reading vs. executing**.

`references` are meant to be read and understood by the model. They must be loaded into the model context and therefore consume tokens. Their purpose is to provide knowledge, rules, and background to help the model make correct decisions.

`scripts`, on the other hand, are meant to be executed. They run directly via commands and do not need to be loaded into the model context. Their goal is to produce deterministic results, not to be interpreted by the model.

## Progressive Disclosure

Progressive disclosure is a core design principle of Agent Skills. An agent does not load the entire Skill upfront. Instead, information is revealed in stages—“first check the index, then load the details, and finally use the resources”—so that only information relevant to the current task is introduced.

The goals of this design are:

- To allow the LLM to quickly decide at a high level whether a Skill is needed
- To load detailed execution instructions only after a Skill is selected
- To externalize background knowledge and executable capabilities, keeping the context compact

Based on this principle, a Skill is divided into three layers:

1. **Metadata** The Skill’s `name` and `description`, serving as an index. This layer is always loaded, allowing the LLM to decide whether a Skill is relevant to the task.
2. **Instructions** The remaining content of `SKILL.md` beyond metadata. This is loaded only when the Skill is selected, avoiding unnecessary token usage.
3. **Resources** Mainly `references` and `scripts`. `references` provide rules, documentation, and background; `scripts` provide executable tooling. Neither is part of the core instruction text and both are used only when needed.

## Differences from MCP and Prompts

#### Skills vs. MCP

Skills and MCP operate at different layers.

Skills focus on how an agent should act within a task and belong to the agent’s **behavior layer**. MCP focuses on how context and tools are connected and belongs to the agent’s **interface layer**.

Their design choices also differ:

 Once an MCP connection is established, its content enters the model context directly and continuously consumes tokens.

 Skills, by contrast, use progressive disclosure and load detailed instructions only when selected, making them more token-efficient.

A common question is: if Skills can run scripts, why can’t they replace MCP?

The reason is that a Skill is fundamentally a behavioral specification. Even if it can trigger script execution, it cannot match MCP in terms of security, isolation, and control over tool access and permissions.

As a result, Skills are not meant to replace MCP, but to work alongside it: MCP defines **how capabilities are connected**, while Skills define **how those capabilities are used**.

#### Skills vs. Prompts

Skills can be seen as a formalized version of prompts.

 A prompt is inherently a one-off task input—it focuses only on what to do this time, without concern for reuse, versioning, or long-term stability.

Agent Skills represent an engineering and structured evolution of prompts. They extract reusable, predictable behavior patterns from repeated prompts and turn them into capability units that agents can invoke repeatedly.

As an analogy: for professional, process-driven work, it is better to rely on an experienced worker who already knows the workflow than to retrain a beginner from scratch every time. Skills exist to systematize and preserve these “experienced ways of working,” rather than re-explaining them each time.

## The MCP / Skills / Agent Framework

Future agent systems can be understood as a three-layer structure:

**Agent — General intelligence core** The Agent is the system’s entry point. It interprets user input, decomposes requests into executable tasks, and coordinates and monitors execution. It may call MCP to retrieve external information or invoke Skills for specialized operations. Fundamentally, the Agent is a runtime-oriented component focused on general capabilities such as task planning, language understanding, and workflow orchestration, typically optimized by AI companies.

**MCP** **— Standardized interface layer** MCP abstracts tools, data, and services from the external world into unified, callable interfaces. It addresses how external capabilities are connected safely and reliably, and is usually developed and maintained by infrastructure providers such as model vendors or cloud platforms.

**Skills — Reusable professional modules** Skills encapsulate domain-specific knowledge and operational logic. A Skill typically includes clear documentation, rule constraints, and supporting scripts, packaging expertise from a given domain into reusable capability modules. This layer is well suited to be built by domain experts, allowing professional knowledge itself to become a long-term reusable asset.
