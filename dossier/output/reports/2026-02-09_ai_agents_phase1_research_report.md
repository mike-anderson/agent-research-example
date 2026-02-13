# Phase 1 Research Report: AI Agents - Foundation & History

**Research Date**: February 9, 2026
**Purpose**: Background research for 60-minute talk on AI agents for business audience
**Focus**: Definitions, evolution, architecture, and authoritative sources

---

## Executive Summary

This research establishes the foundational knowledge for understanding AI agents and their rapid evolution from 2023-2026. Key findings:

1. **AI agents** have academic roots in the 1990s but exploded into practical relevance in 2023-2024 with the advent of LLM tool calling capabilities
2. The **ReAct pattern** (Reasoning and Acting, Yao et al. 2022) established the agent loop architecture that powers modern agentic systems
3. **Tool use evolution** accelerated dramatically: GPT-4 function calling (Nov 2023) → Claude tool use (Nov 2023) → MCP standardization (Nov 2024)
4. The **Model Context Protocol (MCP)** solved the "MxN problem" of integrating tools with LLMs, reducing complexity from exponential to linear
5. **Anthropic's Cowork** (Jan 2026) represents the latest evolution: treating AI as a delegable colleague rather than a chatbot
6. A clear **spectrum exists** from reactive chatbots to fully autonomous agents, defined by three core qualities: autonomy, goal-directedness, and persistence

---

## 1. Technical Definitions & Historical Origins

### Early Academic Definitions (1990s)

The concept of autonomous agents was formalized in academic literature throughout the 1990s:

- **Brustoloni (1991)**: "Systems capable of autonomous, purposeful action in the real world"
- **Maes (1995)**: "Computational systems that inhabit some complex dynamic environment, sense and act autonomously in this environment"
- **Franklin and Graesser (1997)**: "A system situated within and a part of an environment that senses that environment and acts on it, over time, in pursuit of its own agenda" (most comprehensive early definition)

**Key Citation Gap**: While Russell & Norvig's *Artificial Intelligence: A Modern Approach* and Wooldridge's work on multi-agent systems are foundational texts, the search did not identify them as the originators of the term "autonomous agent." The formalization appears to have emerged from multiple researchers in parallel during the early-to-mid 1990s.

### Modern LLM-Based Agents (2022-Present)

The modern conception of AI agents diverges significantly from traditional autonomous systems because:

1. **Foundation in language models**: Rather than rule-based or purely reactive systems, LLM agents use natural language reasoning as their core mechanism
2. **Tool use as defining feature**: The ability to call external tools/APIs transformed LLMs from text generators into action-capable agents
3. **Emergent planning capabilities**: Large language models exhibit reasoning and planning abilities not explicitly programmed

---

## 2. Core Agentic Qualities: The Spectrum

Modern AI systems exist on a **spectrum from reactive to fully agentic**, defined by three core qualities:

### The Three Pillars of Agentic Systems

| Quality | Definition | Example |
|---------|------------|---------|
| **Autonomy** | Operates independently without constant human input; decides actions, plans, and executes on its own | Agent identifies it needs data from an API, calls it, parses response, and continues without asking permission |
| **Goal-Directedness** | Receives high-level objectives, breaks them into sub-tasks, reasons through steps, and pursues completion proactively | Given "analyze sales data," agent determines it needs to fetch data, clean it, run analysis, create visualizations, and generate report |
| **Persistence** | Adapts, self-corrects, iterates plans, and maintains progress in dynamic environments despite obstacles | When API call fails, agent retries with backoff, or finds alternative data source, or adjusts analysis scope |

**Supporting Traits**: Reasoning, memory, real-time adaptability, learning from feedback

### The Spectrum in Practice

```
Reactive Chatbot          Grey Zone              Fully Agentic
     │                        │                        │
 ChatGPT ──────── Cowork ──────── Claude Code/Cursor
     │                        │                        │
One-shot response    Multi-step with     Autonomous multi-file
Prompt-dependent     approval gates      workflows with testing
No follow-through    Limited autonomy    Self-correction loops
```

**The Grey Zone**: Systems like Anthropic's Cowork occupy a middle ground:
- More autonomous than chat (multi-step task execution)
- More human-in-the-loop than full agents (requires directory permissions, no cross-session memory)
- Strategic positioning: "AI as colleague you delegate to" rather than "AI you command"

---

## 3. The Agent Loop: ReAct Pattern Origins

### ReAct: Reasoning and Acting (Yao et al., 2022)

The **ReAct pattern** is the foundational architecture for modern LLM agents. Published by Shunyu Yao and colleagues in 2022, it combines:

- **Chain-of-Thought (CoT) prompting**: Internal reasoning traces
- **External action capabilities**: Tool calling and environment interaction

### The ReAct Cycle

```
┌─────────────────────────────────────────┐
│  THOUGHT: What should I do next?        │  ← Reasoning step
│  (Analyze current state, plan action)   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  ACTION: Execute specific operation     │  ← Tool calling
│  (Call calculator, search, API, etc.)   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  OBSERVATION: Process results           │  ← Feedback loop
│  (Incorporate new information)          │
└──────────────┬──────────────────────────┘
               │
               ▼
          Repeat until goal achieved
```

### Key Innovations

1. **Overcomes hallucination**: By retrieving real information (e.g., Wikipedia lookups), agents verify facts rather than relying solely on parametric knowledge
2. **Interpretability**: The explicit Thought-Action-Observation structure makes agent reasoning transparent
3. **Prompt-based implementation**: ReAct is achieved through carefully crafted prompts and parsing logic, not model architecture changes

**Impact**: ReAct established the pattern that frameworks like LangChain, AutoGPT, and now MCP-based systems all implement variations of.

---

## 4. Tool Use Evolution: From Functions to MCP

### Timeline of Tool Calling Capabilities

| Date | Milestone | Significance |
|------|-----------|--------------|
| **March 14, 2023** | GPT-4 launches | Initial model release, API on waitlist |
| **March 14, 2023** | Claude (Anthropic) launches | Parallel development of LLM capabilities |
| **July 6, 2023** | GPT-4 general API availability | Paying developers gain access |
| **November 21, 2023** | Claude 2.1 tool use beta | First Anthropic tool calling: API calls, calculators, databases |
| **November 2023** | GPT-4 Turbo function calling | OpenAI transitions from `functions` to `tools` parameter |
| **March 2024** | Claude 3 family (Haiku, Sonnet, Opus) | Enhanced tool integration and reasoning |
| **June 2024** | Claude 3.5 Sonnet | Advanced coding, math, tool integration |
| **November 2024** | MCP announcement | Anthropic releases Model Context Protocol |
| **November 2025** | Claude Opus 4.5 | 1M context, fine-grained tool streaming |
| **December 2025** | MCP donated to Linux Foundation | Joins Agentic AI Foundation (AAIF) |
| **January 12, 2026** | Claude Cowork launches | Desktop agentic AI for non-coding workflows |

### The Fragmentation Problem (Pre-MCP)

Before standardization, integrating LLMs with tools created an **MxN problem**:

- **M LLMs** (GPT-4, Claude, Gemini, Llama, etc.)
- **N tools** (databases, APIs, file systems, search engines, etc.)
- **M × N custom integrations** required

**Example**: Connecting 5 LLMs to 5 tools = **25 separate integrations**, each with proprietary APIs and protocols.

**Pain points**:
- Information silos in organizations
- Incompatible legacy systems
- Resource-intensive custom development
- No code reuse across projects

---

## 5. Model Context Protocol (MCP): The Standardization Solution

### What is MCP?

**Announced**: November 2024 by Anthropic
**Open source**: Yes, with SDKs in Python, TypeScript, C#, Java
**Governance**: Donated to Linux Foundation's Agentic AI Foundation (December 2025)
**Adoption**: OpenAI, Google DeepMind, Microsoft, and hundreds of community contributors

### How MCP Solves the MxN Problem

MCP transforms integration complexity from **exponential** (M × N) to **linear** (M + N):

**Before MCP**:
```
LLM_A ──custom─→ Tool_1
LLM_A ──custom─→ Tool_2
LLM_B ──custom─→ Tool_1
LLM_B ──custom─→ Tool_2
...25 integrations for 5×5...
```

**With MCP**:
```
LLM_A ──MCP─→ MCP Server (Tool_1)
LLM_B ──MCP─→ MCP Server (Tool_1)
LLM_A ──MCP─→ MCP Server (Tool_2)
...10 integrations for 5+5...
```

### Architecture

**Client-Server Model**:
- **MCP Clients**: AI applications (Claude, GPT-4, etc.) that consume tools
- **MCP Servers**: Wrappers around data sources/tools that expose standardized interfaces
- **Protocol**: JSON-RPC messages over standard transport layers

### Key Features

1. **Standardized data ingestion and transformation**
2. **Contextual metadata tagging**
3. **Bidirectional connections** between data sources and AI tools
4. **Secure, authenticated connections**
5. **Streaming capabilities** (added in later updates)

### Ecosystem Growth

- **Hundreds of MCP servers** now available (reference, third-party, community)
- **Major platform integrations**: Microsoft C# SDK, community servers for Slack, GitHub, Notion, databases, etc.
- **Rapid adoption**: Industry coalesced around MCP as de facto standard within months

---

## 6. Authoritative Voices: Who's Shaping the Agent Narrative?

### Andrew Ng: The Evangelist of Agentic AI

Andrew Ng has emerged as **the most prominent authoritative voice** on agentic AI for business audiences:

**Quote**: "Agentic AI workflows are the one most important AI technology trend"

**Key Talks (2025)**:
1. **AAAI-25 Keynote** (February 28, 2025): "AI, Agents and Applications"
2. **ASU+GSV Summit** (April 11, 2025): Agentic AI workflows, foundation models, application layer opportunities
3. **Snowflake BUILD** (June 17, 2025): "Enabling Everyone To Build With AI"
4. **Snowflake BUILD Fireside Chat** (November 10, 2025): "The AI Blueprint for the Next Decade"

**Themes**:
- Agentic orchestration layers make building applications easier
- Reduced software development costs through AI agents
- Foundation models + agentic workflows = new application layer opportunities
- Rapid prototyping and best practices for building with AI

**Platforms**: YouTube, Coursera, DeepLearning.AI's AI Developer Conference

### Other Key Voices to Investigate

- **Anthropic Team**: Blog posts on Claude releases, MCP, Cowork vision
- **OpenAI Research**: Function calling, GPT-4 capabilities, agent safety
- **Academic Researchers**: Yao et al. (ReAct), CoT researchers
- **Practitioner Talks**: StaffPlus, InfoQ, QCon presentations on production agent systems

---

## 7. The Agentic Spectrum: Tools Comparison

### Comparison Matrix: Coding Agents (2024-2025)

| Capability | Claude Code | Cursor | GitHub Copilot |
|------------|-------------|--------|----------------|
| **Multi-step planning** | ✅✅✅ Hierarchical memory, subagents | ✅✅ Composer mode | ❌ Limited planning |
| **Autonomous execution** | ✅✅✅ End-to-end workflows | ✅✅ 8 parallel agents | ❌ Real-time suggestions only |
| **Multi-file modification** | ✅✅✅ Context via CLAUDE.md | ✅✅ Semantic search (+12.5% accuracy) | ✅ Basic multi-file |
| **Testing/debugging** | ✅✅✅ 77.2% SWE-bench solve rate | ✅✅ Good debugging | ✅ Moderate |
| **Interface** | Terminal CLI | VS Code fork IDE | IDE extensions (VS Code, JetBrains) |
| **Cost** | Included in Claude Pro | ~$20/mo | $10/mo |
| **Target user** | Terminal workflows, CI/CD automation | Teams scaling to 500+ engineers | Microsoft ecosystem, broad IDE users |
| **Agentic rating** | **Fully Agentic** | **Supervised Agentic** | **Reactive/Assistive** |

### Key Findings

1. **Claude Code**: Highest autonomy, best for complex refactoring and multi-step workflows
2. **Cursor**: Balance of IDE integration and agentic capabilities, visual diffs, multi-model support
3. **GitHub Copilot**: Strong at real-time completions, less agentic, added issue completion in 2025 but still not fully autonomous

**Notable**: Cursor achieves **39% higher merged PR rate** through multi-file coordination capabilities

**Trade-offs**: AI coding tools can increase task time by 19% or code duplication by 8x without proper context/guidance

---

## 8. Anthropic's Cowork: AI as Colleague

### Launch Details

- **Announced**: January 12, 2026 (research preview)
- **Platform**: macOS app (Windows/Linux planned, no timeline)
- **Access**: Claude Max subscribers → Pro ($20/mo) on Jan 16 → Team/Enterprise by Jan 23
- **Powered by**: Claude Opus 4.5 (November 2025)

### Meta-Story: Built with Claude Code

Cowork was **built in ~10 days by four engineers using Claude Code** — a compelling example of agents building agents.

### Capabilities

1. **Multi-step autonomous tasks**: File organization, document creation, spreadsheet generation, workflow automation
2. **Sub-agent coordination**: Parallel task execution
3. **Agent Skills**: File format handling (XLSX, PDF)
4. **Browser access**: Via Chrome integration
5. **Directory-scoped**: Works within user-granted directories

### Limitations & Strategic Positioning

**Limitations**:
- No memory between sessions
- No Projects integration
- macOS-only at launch
- High token usage may hit Pro plan limits
- Security concerns: prompt injection vulnerabilities via Files API (disclosed October 2025, unpatched at launch)

**Positioning**: Anthropic frames Cowork as "delegating to a colleague" rather than "commanding a chatbot" — deliberately positioning in the grey zone between chat and full autonomy to balance capability with safety/control.

---

## 9. Key Insights for Business Audience

### The 2025 → 2026 Shift

**2025**: AI adoption = being able to use ChatGPT effectively (text-in, text-out)

**2026**: AI adoption = understanding workflows and agents (goal-in, results-out)

### The Spectrum Helps Explain the Grey Zone

Not all "agents" are created equal. Understanding the spectrum helps business leaders:

1. **Evaluate tools** based on actual autonomy vs. marketing claims
2. **Assess risk/control trade-offs** (full autonomy vs. supervised agency)
3. **Match use cases** to appropriate level of agency

### The Architecture Matters

The agent loop (ReAct pattern) and tool use (MCP) are **not just technical details** — they explain:

- **Why agents can fail**: Loop iterations can go wrong (bad observations, poor reasoning)
- **Why standardization matters**: MCP reduces integration costs from M×N to M+N
- **Why oversight is needed**: Persistent, autonomous systems need guardrails

### Practical Implications

1. **Tool selection**: Choose based on agentic qualities needed (autocomplete vs. supervised vs. autonomous)
2. **Workflow design**: Design for agent capabilities (delegation vs. direct instruction)
3. **Source provenance**: Critical for trust (your research agent example)
4. **Cost-benefit**: AI can slow down tasks or introduce duplication without proper context

---

## 10. Sources Bibliography

### Academic & Technical Papers
1. Brustoloni (1991) - Early autonomous agent definition
2. Maes (1995) - Computational systems in dynamic environments
3. Franklin and Graesser (1997) - Comprehensive agent definition
4. Yao et al. (2022) - ReAct: Reasoning and Acting pattern

### Company Announcements & Blogs
5. Anthropic MCP announcement (November 2024): https://www.anthropic.com/news/model-context-protocol
6. Anthropic Claude 2.1 (November 21, 2023): https://www.anthropic.com/news/claude-2-1
7. Anthropic Cowork launch (January 12, 2026): https://claude.com/blog/cowork-research-preview
8. OpenAI GPT-4 API general availability (July 6, 2023): https://openai.com/index/gpt-4-api-general-availability/
9. OpenAI platform changelog: https://platform.openai.com/docs/changelog
10. Microsoft MCP C# SDK partnership: https://developer.microsoft.com/blog/microsoft-partners-with-anthropic-to-create-official-c-sdk-for-model-context-protocol

### Industry Analysis & Comparisons
11. InfoQ MCP coverage: https://www.infoq.com/news/2024/12/anthropic-model-context-protocol/
12. Wikipedia Model Context Protocol: https://en.wikipedia.org/wiki/Model_Context_Protocol
13. Augment Code tool comparison: https://www.augmentcode.com/tools/ai-code-comparison-github-copilot-vs-cursor-vs-claude-code
14. Angelo Lima agent comparison: https://angelo-lima.fr/en/claude-code-vs-cursor-vs-copilot-en/
15. InfoQ Cowork coverage: https://www.infoq.com/news/2026/01/claude-cowork/

### Authoritative Thought Leaders
16. Andrew Ng AAAI-25 keynote: https://aaai.org/conference/aaai/aaai-25/aaai-25-invited-speakers/
17. Andrew Ng ASU+GSV Summit: https://www.youtube.com/watch?v=8m4T8ooO5hs
18. Andrew Ng Snowflake BUILD 2025: https://www.youtube.com/watch?v=XOJ_QuriBmA
19. DeepLearning.AI conference: https://ai-dev.deeplearning.ai

### Agentic Qualities & Definitions
20. Salesforce on agentic AI: https://www.salesforce.com/agentforce/what-is-agentic-ai/
21. AWS on agentic AI: https://aws.amazon.com/what-is/agentic-ai/
22. IBM on agentic AI: https://www.ibm.com/think/topics/agentic-ai
23. Workday on agentic AI: https://www.workday.com/en-ch/topics/ai/agentic-ai.html

### ReAct Pattern
24. Prompting Guide - ReAct: https://www.promptingguide.ai/techniques/react
25. Daily Dose of DS - ReAct implementation: https://www.dailydoseofds.com/ai-agents-crash-course-part-10-with-implementation/
26. IBM on ReAct agents: https://www.ibm.com/think/topics/react-agent

### Historical Context
27. SearchEngine Journal ChatGPT timeline: https://www.searchenginejournal.com/history-of-chatgpt-timeline/488370/
28. Anthropic timeline: https://timelines.issarice.com/wiki/Timeline_of_Anthropic
29. Wikipedia Autonomous Agent: https://en.wikipedia.org/wiki/Autonomous_agent

---

## 11. Next Steps

### For Phase 2 Research:
1. **Deep dive on Andrew Ng's talks** (use Firecrawl to extract slides/transcripts)
2. **Analyze your research agent architecture** as a case study (MCP tools: Perplexity, Firecrawl, Excel, Office 365, Knowledge)
3. **Find additional authoritative talks** from practitioners (StaffPlus, QCon, InfoQ)
4. **Research business use cases and ROI metrics** for agent adoption
5. **Investigate failure modes** and limitations of current agent systems

### For Talk Development:
1. **Create diagrams** (agent loop, MCP architecture, agentic spectrum)
2. **Develop narrative arcs** connecting history → architecture → practical tools → business implications
3. **Prepare case study** of your research agent (workflow, tool orchestration, lessons learned)
4. **Build concrete examples** for each abstract concept
5. **Identify demo opportunities** (live Cowork demo? Claude Code example?)

---

## Appendix: Raw Research Data

All raw Perplexity search outputs are saved in `/repo/dossier/research/sources/` for future reference and verification:

- `2026-02-09_agents_search_01.json` - Agent definitions and history
- `2026-02-09_agents_search_02.json` - ReAct pattern origins
- `2026-02-09_agents_search_03.json` - Tool use evolution timeline
- `2026-02-09_agents_search_04.json` - MCP announcement and problem solved
- `2026-02-09_agents_search_05.json` - Anthropic Claude tool use timeline
- `2026-02-09_agents_search_06.json` - Andrew Ng talks and thought leaders
- `2026-02-09_agents_search_07.json` - Cowork launch details
- `2026-02-09_agents_search_08.json` - Agentic qualities framework
- `2026-02-09_agents_search_09.json` - Coding agent comparison

---

**Report Compiled**: February 9, 2026
**Total Sources**: 29 primary sources + 9 raw search outputs
**Research Phase**: Phase 1 (Foundation) — Complete
