# Research & Content Plan: AI Agents Talk for Business Audience

## Project Overview
**Talk Title**: AI Agents: Transforming Business Workflows
**Duration**: 60 minutes
**Audience**: Business leaders, low technical background
**Core Thesis**: Moving from AI that suggests (2025) to AI that executes (2026)

## Research Objectives

### Phase 1: Foundation Research - Agent Definitions & History
**Goal**: Establish authoritative definitions and trace the evolution of AI agents

**Research Tasks**:
1. **Technical Definition of "Agent"**
   - Search for academic/industry definitions (Russell & Norvig, Wooldridge, etc.)
   - Identify who coined "AI agent" terminology
   - Document consensus definitions vs. evolving interpretations

2. **Agentic Qualities Framework**
   - What makes a system "agentic" vs. just "interactive"?
   - Spectrum analysis: Chat → Cowork → Claude Code/Cursor/Copilot CLI
   - Key properties: autonomy, goal-directedness, persistence, tool use

3. **Agent Loop/Architecture**
   - Origins of ReAct pattern (Thought-Action-Observation)
   - LangChain/LlamaIndex agent frameworks - who pioneered this?
   - Anthropic's approach vs. industry alternatives

4. **Tool Use & MCP Evolution**
   - History: Function calling in GPT-3.5/GPT-4 (2023)
   - Anthropic's tool use API development timeline
   - Model Context Protocol (MCP) - why it was created, what problem it solves
   - Comparison to alternatives (LangChain tools, AutoGPT, etc.)

**Authoritative Sources to Target**:
- Anthropic blog posts (Claude 3.5, Cowork launch, MCP announcement)
- OpenAI research (function calling, GPT-4 tools)
- Academic: AI agent textbooks (Russell/Norvig), recent papers on LLM agents
- Industry thought leaders: Andrew Ng, Yann LeCun, Andrej Karpathy
- Practitioner talks: StaffPlus/InfoQ/QCon talks on agents
- Company engineering blogs: Google, Microsoft, Anthropic, OpenAI

### Phase 2: Landscape & Case Studies Research
**Goal**: Document real-world agent implementations and compare approaches

**Research Tasks**:
1. **Agent Tool Landscape**
   - Claude Code, Cursor, Windsurf, GitHub Copilot CLI - comparison matrix
   - What makes each "agentic"? Where's the grey zone?
   - Cowork positioning - how does Anthropic frame it?

2. **Business Use Cases**
   - Real-world agent deployments (research, coding, customer service, data analysis)
   - ROI stories and productivity metrics
   - Failure modes and limitations

3. **Your Research Agent Case Study**
   - Document architecture (MCP tools: Perplexity, Firecrawl, Excel, Office 365, Knowledge)
   - Workflow orchestration approach
   - Source provenance strategy
   - Lessons learned - what worked, what didn't

**Deliverable**: Comparative analysis document + case study writeup

### Phase 3: Synthesis & Narrative Development
**Goal**: Craft the talk narrative with clear storyline and compelling examples

**Key Narrative Arcs**:
1. **The Evolution Arc**: Text-in-text-out → Chatbots → Agentic systems
2. **The Definition Arc**: What IS an agent? (with concrete examples)
3. **The Architecture Arc**: Agent loop, tool use, MCP - how it all fits together
4. **The Practical Arc**: Real tools, real workflows, real results
5. **The Future Arc**: 2026 and beyond - what business leaders need to know

**Content Structure** (60min talk):
- **0-10min**: Hook + Evolution (how we got here)
- **10-25min**: Definitions + Architecture (agent loop, tool use, MCP)
- **25-40min**: Tools Comparison + Case Study (Cowork, Claude Code, your research agent)
- **40-55min**: Business Implications + Workflows
- **55-60min**: Q&A

### Phase 4: Content Creation
**Goal**: Produce slide deck, speaker notes, and supporting materials

**Deliverables**:
1. PowerPoint slide deck (target: 30-40 slides for 1hr with Q&A)
2. Speaker notes (detailed talking points for each slide)
3. Research bibliography (saved sources in `research/sources/`)
4. Diagrams:
   - Agent loop diagram (Mermaid sequence diagram)
   - Tool use architecture (Mermaid flowchart)
   - Spectrum visualization: Chat → Agents (D2 or Mermaid)
   - MCP architecture diagram (PlantUML or Mermaid)
5. Optional: One-page handout (key takeaways for attendees)

## File Organization

```
research/
├── sources/
│   ├── 2026-02-XX_agents_search_01.json (Perplexity raw output)
│   ├── 2026-02-XX_agents_search_02.json
│   ├── 2026-02-XX_mcp_research_01.json
│   ├── 2026-02-XX_tool_use_history.json
│   └── sources_bibliography.md
└── notes/
    ├── 2026-02-XX_agent_definitions.md
    ├── 2026-02-XX_architecture_notes.md
    └── 2026-02-XX_case_study_outline.md

output/
├── reports/
│   ├── 2026-02-XX_agents_talk_research_report.md
│   └── 2026-02-XX_talk_outline.md
├── diagrams/
│   ├── 2026-02-XX_agent_loop.mermaid
│   ├── 2026-02-XX_tool_use_flow.mermaid
│   ├── 2026-02-XX_agent_spectrum.d2
│   └── 2026-02-XX_mcp_architecture.mermaid
└── data/
    └── 2026-02-XX_agents_talk_presentation.pptx
```

## Research Methodology

### Perplexity Research Strategy
Following the iterative research framework from CLAUDE.md:

**Phase 1: Discovery** (2-3 broad searches)
- "AI agent definition history who coined the term"
- "LLM agent architectures ReAct pattern origins"
- "Model Context Protocol MCP Anthropic what problem does it solve"

**Phase 2: Exploration** (5-8 targeted follow-ups)
- Deep dive on agent loop architecture
- Tool use evolution (GPT-4 function calling to MCP)
- Authoritative talks and blogs on AI agents
- Cowork vs Claude Code vs Cursor comparison
- Agentic qualities spectrum analysis

**Phase 3: Deep Dive** (1-2 comprehensive research calls)
- Comprehensive agent frameworks analysis (focus on: definitions, architectures, tool use patterns)
- Business adoption of AI agents (focus on: workflows, ROI, use cases)

**Phase 4: Source Verification** (Firecrawl)
- Extract full content from key blog posts (Anthropic, OpenAI)
- Verify technical claims from documentation
- Capture slide decks from authoritative talks

### Critical Success Factors
1. **Authoritative sourcing**: Prioritize researchers, company engineering blogs, academic papers
2. **Save all raw output**: Every Perplexity call → JSON file in `research/sources/`
3. **Balanced depth**: Technical enough to be credible, simple enough for business audience
4. **Concrete examples**: Every abstract concept needs a practical example
5. **Visual aids**: Diagrams must be validated with Kroki before committing

## Open Questions for User
1. Timeline for delivery?
2. Output format preferences (PowerPoint, Markdown, both)?
3. Desired technical depth (high-level concepts vs. moderate architecture detail)?
4. Research focus balance (external sources vs. your case study)?
5. Are there specific authoritative voices you want cited (e.g., Anthropic team, specific researchers)?
6. Should we include live demos or just screenshots/diagrams?

## Next Steps (Post-Approval)
1. Execute Phase 1 research (definitions, history, architecture)
2. Review findings and refine research direction
3. Execute Phase 2 research (landscape, case studies)
4. Draft talk outline and get feedback
5. Create diagrams (all validated with Kroki)
6. Build slide deck
7. Iterate based on feedback
