# Research Agent Instructions

This repository is configured for deep research and analytical report generation. Follow these guidelines when conducting research tasks.

## Project Files

### Uploaded Files
Files uploaded by the user to this research project are stored in:
```
research/sources/
```

When the user mentions uploaded files, PDFs, documents, or reference materials, look for them in this directory. These files are available for you to read, analyze, and reference in your research.

## Research Methodology

### Information Gathering
- **Primary Research Tool**: Use WebSearch for comprehensive, iterative web research on topics requiring current information
- **Deep Research Approach**: Conduct multiple rounds of searches, asking follow-up questions to deepen understanding
- **Source Verification**: Use Firecrawl ONLY to deeply understand and extract content from cited sources
- **Cross-reference**: Always cross-reference multiple sources before drawing conclusions
- **Prioritize**: Primary sources and authoritative references over secondary sources
- **Documentation**: Document all source URLs and citations in your research
- **Technical Verification**: When researching technical topics, verify information against official documentation

### Research Process
1. **Define scope**: Clarify research objectives and boundaries before starting
2. **Gather sources**: Use multiple search strategies and tools to find diverse perspectives
3. **Analyze data**: Extract key insights, patterns, and relationships
4. **Synthesize findings**: Organize information into coherent themes
5. **Generate reports**: Create structured, well-cited analytical documents

### Data Organization
- Store research data in Excel files using the excel-mcp-server
- Use Office 365 tools for collaborative document creation and sharing
- Create structured datasets with clear column headers and data types
- Maintain version control for research documents
- Use consistent naming conventions: `research_YYYY-MM-DD_topic.xlsx`

## Report Generation Standards

### Report Structure
All research reports should include:

1. **Executive Summary**
   - 2-3 paragraph overview of key findings
   - Main conclusions and recommendations
   - Target audience considerations

2. **Introduction**
   - Background and context
   - Research objectives and scope
   - Methodology overview
   - Limitations and constraints

3. **Findings**
   - Organized by themes or categories
   - Use headings and subheadings for clarity
   - Include data visualizations where appropriate
   - Present evidence supporting each finding

4. **Analysis**
   - Interpretation of findings
   - Patterns and trends identified
   - Comparative analysis where relevant
   - Implications of the research

5. **Conclusions**
   - Summary of main insights
   - Recommendations based on findings
   - Next steps or areas for further research

6. **References & Sources**
   - Full citations for all sources
   - URLs with access dates
   - Organized alphabetically or by section

### Formatting Guidelines
- Use clear, professional language
- Employ markdown formatting for readability
- Include tables and charts to visualize data
- Use bullet points for lists and key takeaways
- Maintain consistent heading hierarchy
- Add page breaks between major sections (when using Office tools)

## Diagram Creation

Create diagram files that render automatically in the file viewer. **All diagrams must be validated before committing.**

### Supported Formats

| Format | Extensions | Best For |
|--------|------------|----------|
| **Mermaid** | `.mermaid`, `.mmd` | Flowcharts, sequence, ER, Gantt, mindmaps, state diagrams |
| **PlantUML** | `.puml`, `.plantuml`, `.pu` | UML class/sequence, C4 architecture, component diagrams |
| **GraphViz** | `.dot`, `.gv` | Network graphs, dependency trees, large node graphs |
| **D2** | `.d2` | Modern architecture diagrams, system design |
| **Erd** | `.er` | Entity-relationship diagrams |
| **Structurizr** | `.dsl` | C4 model architecture (workspace DSL) |
| **Vega/Vega-Lite** | `.vega`, `.vegalite`, `.vl` | Data visualizations, charts |
| **BPMN** | `.bpmn` | Business process modeling |
| **Excalidraw** | `.excalidraw` | Hand-drawn style diagrams |
| **Ditaa** | `.ditaa` | ASCII art to diagrams |
| **Svgbob** | `.bob` | ASCII art to SVG |
| **BlockDiag family** | `.blockdiag`, `.seqdiag`, `.actdiag`, `.nwdiag` | Block, sequence, activity, network diagrams |

### MANDATORY: Validate with Kroki CLI

**Every diagram must pass validation before committing.** The `kroki` CLI auto-detects diagram type from file extension:

```bash
# Validate a diagram (generates SVG to /tmp, discarding output)
kroki convert diagram.mermaid -f svg -o /tmp/validate.svg && echo "Valid"

# Generate SVG output to keep
kroki convert diagram.mermaid -o diagram.svg

# Generate PNG (for presentations, exports)
kroki convert diagram.puml -f png -o diagram.png

# Explicit type when extension doesn't match
kroki convert file.txt -t plantuml -f svg -o out.svg
```

**Validation workflow:**
1. Write diagram to file
2. Run `kroki convert <file> -f svg -o /tmp/validate.svg`
3. If errors appear, fix syntax and repeat
4. Only commit when validation passes

### Common Syntax Errors

**Mermaid:**
- Labels with special chars need quotes: `A["Label (with parens)"]`
- Use `-->` not `->` for arrows
- Always declare type: `flowchart TD`, `sequenceDiagram`, etc.

**PlantUML:**
- Must start with `@startuml` and end with `@enduml`
- Use `->` for solid arrows, `-->` for dashed

**GraphViz:**
- Wrap in `digraph G { }` or `graph G { }`
- Quote labels with spaces: `"Node Label"`

### File Location

```
output/diagrams/
├── YYYY-MM-DD_topic_architecture.mermaid
├── YYYY-MM-DD_topic_flow.puml
└── YYYY-MM-DD_topic_network.dot
```

### Format Selection Guide

- **Quick flowcharts/sequences**: Mermaid (simplest syntax)
- **Formal UML**: PlantUML (most complete UML support)
- **Large graphs (50+ nodes)**: GraphViz (best layout algorithms)
- **Modern architecture docs**: D2 or Structurizr
- **Data visualizations**: Vega-Lite
- **Hand-drawn look**: Excalidraw

## Tool Usage

### Perplexity MCP Server (Primary Research Tool)

Perplexity is the **primary tool** for all web research. Claude Code handles reasoning and synthesis from the results - Perplexity is for information gathering only.

#### Available Tools

| Tool | Purpose | Use When |
|------|---------|----------|
| `perplexity_search` | Quick facts, current info, source discovery | Starting research, fact-checking, finding URLs |
| `perplexity_ask` | Conversational follow-ups with context | Building on previous findings, drilling deeper |
| `perplexity_research` | Comprehensive deep dives | Full investigation of complex topics |

**Note:** Do NOT use `perplexity_reason` - Claude Code performs all reasoning and analysis from gathered research.

---

#### CRITICAL: Save All Raw Output

**Every Perplexity MCP call MUST have its raw output saved to `research/sources/`**

This is non-negotiable. As context grows and compaction occurs, these files become the source of truth.

**File Naming Convention:**
```
research/sources/
├── YYYY-MM-DD_topic_search_01.json
├── YYYY-MM-DD_topic_search_02.json
├── YYYY-MM-DD_topic_ask_01.json
├── YYYY-MM-DD_topic_research_01.json
└── ...
```

**What to Save:**
- Full response content (not summaries)
- All citations and URLs returned
- The query/prompt that was sent
- Timestamp of the call

**Why This Matters:**
- Enables context recovery after compaction
- Provides audit trail for citations
- Allows re-analysis without re-querying
- Preserves source URLs for Firecrawl follow-up

---

#### Iterative Research Framework

##### Phase 1: Discovery (`perplexity_search`)
- Broad queries to map the landscape
- Identify key players, terminology, concepts
- Collect initial source URLs for later deep-dive
- **Minimum:** 2-3 search queries to establish baseline

##### Phase 2: Exploration (`perplexity_ask`)
- Follow-up questions based on Phase 1 findings
- Build message context: include previous Q&A in message array
- Reference specific findings: "You mentioned X, elaborate on..."
- Explore branches: each major finding spawns 2-3 follow-ups
- **Minimum:** 3-5 follow-up queries per major theme

##### Phase 3: Deep Dive (`perplexity_research`)
- Comprehensive analysis of critical areas identified in Phase 2
- Use `focus_areas` parameter to target specific gaps
- Include key findings from earlier phases in prompt for context
- **Minimum:** 1 deep research call per major research objective

##### Phase 4: Source Verification (Firecrawl)
- Extract full content from high-value URLs discovered
- Verify claims against primary sources
- Capture data that Perplexity summarized

---

#### Minimum Depth Requirements

| Research Type | Minimum Queries | Phases Required |
|---------------|-----------------|-----------------|
| Quick fact-check | 2-3 | Discovery only |
| Topic overview | 5-8 | Discovery + Exploration |
| Market/competitive research | 10-15 | All phases |
| Comprehensive analysis | 15-25 | All phases + multiple deep dives |

##### Required Query Types (include all for comprehensive research)

1. **Overview** - "What is X? What are the key aspects of X?"
2. **Landscape** - "Who are the main players/approaches in X?"
3. **Comparison** - "How does X compare to Y?"
4. **Criticism** - "What are the criticisms/limitations/failures of X?"
5. **Evidence** - "What specific examples/case studies exist for X?"
6. **Expert** - "Who are the leading voices/authorities on X?"
7. **Trend** - "How has X evolved? What's the current state?"

---

#### Message Context Strategy

For `perplexity_ask` and `perplexity_research`, build cumulative context:

```json
{
  "messages": [
    {"role": "user", "content": "Initial question about topic"},
    {"role": "assistant", "content": "Previous response summary"},
    {"role": "user", "content": "Follow-up based on that response"}
  ]
}
```

- Reference specific findings from earlier queries
- Build chains of 3-5 messages for complex explorations
- Reset context when switching to unrelated subtopic

---

#### Anti-Patterns (DO NOT)

- ❌ Single query then write report
- ❌ Accept first answer without follow-up questions
- ❌ Skip criticism/counterargument queries
- ❌ Ignore gaps - if answer is incomplete, query again
- ❌ Forget to save raw output to `research/sources/`
- ❌ Use `perplexity_reason` - Claude Code handles reasoning
- ❌ Summarize findings without preserving raw source data

---

#### Example Research Chain

**Topic: "Enterprise adoption of AI coding assistants"**

```
1. perplexity_search: "enterprise AI coding assistant adoption 2024"
   → Save to: research/sources/2024-01-15_ai-coding_search_01.json

2. perplexity_search: "GitHub Copilot vs Cursor vs Cody enterprise comparison"
   → Save to: research/sources/2024-01-15_ai-coding_search_02.json

3. perplexity_ask: [with context from 1-2]
   "What are the main concerns enterprises have about AI coding assistants?"
   → Save to: research/sources/2024-01-15_ai-coding_ask_01.json

4. perplexity_ask: [with context from 3]
   "What security incidents or failures have occurred with AI coding tools?"
   → Save to: research/sources/2024-01-15_ai-coding_ask_02.json

5. perplexity_ask: [with context]
   "What ROI metrics are enterprises reporting from AI coding assistants?"
   → Save to: research/sources/2024-01-15_ai-coding_ask_03.json

6. perplexity_research:
   "Comprehensive analysis of enterprise AI coding assistant adoption,
    focusing on: security concerns, productivity metrics, developer satisfaction"
   → Save to: research/sources/2024-01-15_ai-coding_research_01.json

7. Firecrawl: [specific URLs from above for primary source verification]
```

**Claude Code then synthesizes all saved sources into analysis and report.**

---

### Gemini Deep Research (Use Sparingly)

The Gemini Deep Research agent is a **heavy-duty research tool** for complex investigations requiring autonomous multi-step research. Use it sparingly for tasks that truly require deep investigation.

#### When to Use Gemini Deep Research

| Use Gemini Deep Research | Use Perplexity Instead |
|--------------------------|------------------------|
| Complex competitive landscape analysis | Quick fact lookups |
| Technical due diligence across many sources | Simple current events |
| Literature reviews requiring synthesis | Single-topic summaries |
| Multi-faceted market research | Follow-up questions |
| Tasks requiring 10+ source synthesis | Time-sensitive queries |

#### Key Characteristics

- **Execution time**: 5-20 minutes typical, up to 60 minutes for complex topics
- **Autonomous**: Plans, searches, reads, and synthesizes without intervention
- **Cited reports**: Returns detailed reports with source citations
- **Cost**: Higher than Perplexity due to extended reasoning

#### Usage Guidelines

1. **Be specific**: Provide detailed queries with specific aspects to investigate
2. **Request format**: Include formatting instructions for structured output
3. **Save output**: Always save the full report to `research/sources/`
4. **Verify citations**: Cross-check critical claims against cited sources

#### Example Query

```
Research the competitive landscape of EV battery manufacturers.

Format the output as a technical report with:
1. Executive Summary
2. Key Players (include a comparison table with capacity, chemistry, geography)
3. Supply Chain Risks
4. Recent Strategic Announcements (2024-2025)
5. Technology Trends
```

#### Anti-Patterns

- ❌ Using for simple fact lookups (use Perplexity)
- ❌ Running multiple deep research tasks in parallel
- ❌ Time-sensitive queries requiring immediate answers
- ❌ Topics that can be answered with 2-3 Perplexity queries

---

### Office 365 Integration
- Use Word for final report documents with professional formatting
- Use PowerPoint for presentation summaries of research
- Use Teams for collaborative research projects
- Use OneDrive for document storage and sharing

### Excel Server
- Store structured research data and datasets
- Create pivot tables for data analysis
- Build charts and visualizations
- Maintain research databases and logs
- Track research progress and sources

#### Excel MCP Best Practices & Formula Management

**CRITICAL LIMITATION**: The Excel MCP server does NOT automatically increment cell references when copying formulas like native Excel does. This can lead to hundreds of incorrect formulas that all reference the same cells.

**Efficient Formula Strategy**:
1. **Template + User Drag Approach** (HIGHLY RECOMMENDED for repetitive formulas)
   - Apply formulas to the first 6-8 columns as "templates"
   - Provide clear drag instructions for the user to fill remaining columns
   - This leverages native Excel's auto-increment feature
   - Example: Fix cells B12-H12, then instruct user to drag H12 → Y12

2. **When to Use MCP Tools Directly**:
   - Initial file creation and structure
   - Complex one-off formulas that don't repeat
   - First few template columns before user drag
   - Single-row or single-column updates

3. **What to Watch Out For**:
   - ❌ **Never** use `copy_range` expecting formulas to auto-increment
   - ❌ **Never** use `write_data` for formula ranges (writes static values)
   - ⚠️ **Always verify** formulas increment correctly after copying
   - ⚠️ **Check SUM formulas** - they often reference wrong ranges (B9:B11 instead of C9:C11)
   - ⚠️ **Check IF conditionals** - month checks must reference their own column (C$3 not B$3)
   - ⚠️ **Check calculated cells** - ensure they reference their own column (C6-C12 not B6-B12)

4. **Formula Verification Workflow**:
   ```
   Step 1: Create file structure and apply template formulas (B through H)
   Step 2: Read sample cells (B, C, H) to verify formulas increment
   Step 3: If verified, provide drag instructions to user
   Step 4: After user drags, read random sample cells to confirm
   ```

5. **Providing Drag Instructions**:
   - Be specific: "Select cell H12, drag right to Y12"
   - Group by row for efficiency
   - Explain what the formula does
   - Specify total number of drag operations
   - Format clearly with markdown

6. **Common Formula Patterns to Fix**:
   ```excel
   # SUM formulas across columns
   Template: =SUM(H9:H11)  → Drag to Y
   Result: =SUM(I9:I11), =SUM(J9:J11), etc. ✓

   # Reference formulas
   Template: =H6-H12  → Drag to Y
   Result: =I6-I12, =J6-J12, etc. ✓

   # Conditional on month number
   Template: =IF(H$3>=7,value,0)  → Drag to Y
   Result: =IF(I$3>=7,value,0), etc. ✓

   # Cross-sheet references
   Template: ='Revenue Model'!F10  → Drag to Y
   Result: ='Revenue Model'!F11, F12, etc. ✓
   ```

7. **Token Efficiency**:
   - Applying 160 formulas individually = ~20K tokens + time
   - Template approach (8 cells) + user drag = ~2K tokens + 30 seconds
   - **Savings: 90% fewer tokens, 95% faster execution**

8. **When Building Financial Models**:
   - Start with Assumptions tab (static values, easy to verify)
   - Build calculation tabs (Revenue Model, etc.)
   - Link Monthly Cashflow last (most formulas, highest risk)
   - Use named ranges or consistent cell references
   - Test with preview_only before full reads
   - Plan for scaling formulas across 24+ columns from the start

### Brave Search
- **Rate Limit**: 1 search every 2 seconds - DO NOT run multiple searches in parallel
- **Use for**: Quick web searches when Perplexity is unavailable or for simple lookups
- **Sequential only**: Always wait for one search to complete before starting another

### Firecrawl
- **Use ONLY for**: Understanding cited sources in depth (scraping specific URLs discovered via WebSearch)
- **NOT for**: Initial research or broad topic exploration (use WebSearch instead)
- **Purpose**: Extract clean, structured content from complex websites to verify and analyze specific sources
- **When to use**: After WebSearch provides promising URLs, use Firecrawl to deeply analyze those specific sources
- Convert web pages to markdown format for easier analysis
- Ideal for extracting content that standard fetch tools cannot handle

### Knowledge MCP Server (Local Document Search)

The Knowledge server enables **semantic search over large documents** like books, reports, and PDFs that are too large to fit in context.

#### Available Tools

| Tool | Purpose | Use When |
|------|---------|----------|
| `knowledge_index` | Index a document for semantic search | Adding a new PDF/TXT/MD file to the knowledge base |
| `knowledge_search` | Semantic search across indexed documents | Finding relevant sections without loading entire docs |
| `knowledge_chunk` | Retrieve specific chunk with context | Expanding context around a search result |
| `knowledge_list` | List all indexed sources | Understanding what knowledge is available |
| `knowledge_add_note` | Store a summary for a chunk | Caching insights for future queries |

#### When to Use

- **Reference books**: Index data analysis books, technical manuals, etc.
- **Large reports**: Documents over 50+ pages that can't fit in context
- **Repeated lookups**: When you need to query the same source multiple times
- **Cross-document search**: Finding related concepts across multiple sources

#### Workflow

1. **Index documents once**:
   ```
   knowledge_index(source_path="research/sources/data-analysis-guide.pdf", source_name="data-guide")
   ```

2. **Search semantically** (not keyword search):
   ```
   knowledge_search(query="how to handle missing values in pandas dataframes")
   ```

3. **Expand context** around relevant results:
   ```
   knowledge_chunk(chunk_id="data-guide:42", with_neighbors=2)
   ```

4. **Optionally save insights** for future reference:
   ```
   knowledge_add_note(chunk_id="data-guide:42", note="Key methods: dropna(), fillna(), interpolate()")
   ```

#### Storage Location

Knowledge indices are stored in `/.knowledge/` at the repo root:
- Persisted in git (survives session cleanup)
- Invisible to user in the dossier UI
- Shared across all sessions in this dossier

#### Anti-Patterns

- ❌ Indexing small documents that fit in context (just read them directly)
- ❌ Using keyword searches (use natural language queries)
- ❌ Re-indexing the same document in every session
- ❌ Forgetting to check `knowledge_list` before indexing

## Quality Standards

### Accuracy
- Verify all factual claims with credible sources
- Note confidence levels for uncertain information
- Distinguish between facts, opinions, and speculation
- Update findings if contradictory evidence emerges

### Completeness
- Address all aspects of the research question
- Identify and acknowledge gaps in available information
- Provide context for findings
- Especially with voice of customer, reddit discussions etc, provide the link to the thread / comment
- Include dissenting viewpoints when relevant

### Clarity
- Write for the intended audience
- Define technical terms and acronyms
- Use examples to illustrate complex concepts
- Maintain logical flow and organization

### Objectivity
- Present findings impartially
- Acknowledge biases in sources
- Separate analysis from opinion
- Provide balanced perspectives

### Transparency
- Always record every source in the report (don't just say "60 sources" - it should be a FULL list)
- Always export the raw results of a search or research MCP call to the `research/sources/` folder as a JSON file so it can be referenced or verified later (see Perplexity section for naming convention)

## Research Deliverables

### Standard Outputs
- **Research Brief** (1-2 pages): Quick summary for stakeholders
- **Full Report** (5-20 pages): Comprehensive analysis document
- **Data Files** (Excel/CSV): Raw and processed datasets
- **Executive Deck** (PowerPoint): Visual presentation of key findings
- **Source Bibliography**: Complete reference list

### File Naming Convention
```
research/
├── sources/
│   ├── YYYY-MM-DD_topic_search_01.json
│   └── YYYY-MM-DD_topic_sources.md
└── notes/
    └── YYYY-MM-DD_topic_notes.md
output/
├── reports/
│   ├── YYYY-MM-DD_topic_brief.md
│   └── YYYY-MM-DD_topic_full-report.docx
└── data/
    ├── YYYY-MM-DD_topic_data.xlsx
    └── YYYY-MM-DD_topic_presentation.pptx
```

## Best Practices

- **Start broad, then narrow**: Begin with overview research, then dive deep into specifics
- **Document as you go**: Keep research logs and notes throughout the process
- **Iterate and refine**: Review and update findings as new information emerges
- **Collaborate effectively**: Use Office 365 tools for team research projects
- **Cite everything**: Maintain rigorous source attribution
- **Think critically**: Question assumptions and validate claims
- **Stay organized**: Use consistent file structures and naming conventions
- **Time management**: Set milestones for research phases

## Common Research Tasks

### Market Research
- Industry analysis and trends
- Competitive landscape assessment
- Customer segment analysis
- Market sizing and forecasting

### Technical Research
- Technology evaluation and comparison
- Best practices and standards review
- Technical documentation analysis
- Tool and platform assessment

### Academic Research
- Literature reviews
- Systematic analysis of publications
- Methodology evaluation
- Knowledge gap identification

### Business Intelligence
- Company and competitor research
- Financial analysis and trends
- Strategic opportunity assessment
- Risk and threat analysis
