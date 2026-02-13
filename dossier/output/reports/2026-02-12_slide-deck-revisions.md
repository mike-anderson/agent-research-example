# Slide Deck Revisions - February 12, 2026

## Summary of Changes

Replaced original Slide 18 "Tool Use Efficiency Gains" with two comprehensive slides that better explain the technological breakthroughs enabling 2026 agents.

## Changes Made

### Original Slide 18 (Removed)
- Focused only on Programmatic Tool Calling
- Mentioned Tool Use Examples briefly
- Lacked context on Skills and Tool Search Tool
- Missing the complete picture of how technologies work together

### New Slide 18: Context Efficiency - Loading Only What You Need

**Focus**: Solving the context bloat problem through progressive discovery

**Key Points**:
- The 2024 problem: 72K tokens consumed before work begins
- Agent Skills: Three-tier loading (metadata → instructions → files)
- Tool Search Tool: On-demand discovery with `defer_loading`
- Impact: 85% token reduction (77K → 8.7K tokens)
- Accuracy improvement: Opus 4.5 from 79.5% → 88.1%

### New Slide 19: Execution Efficiency - Reducing Inference Passes

**Focus**: Solving the inference overhead problem through code orchestration

**Key Points**:
- The 2024 problem: Each tool call requires full inference pass
- Programmatic Tool Calling: Claude writes Python script orchestrating multiple tools
- Eliminates 19+ inference passes for 20-tool workflows
- Verified results: 37% token savings, accuracy improvements +2.9 to +4.7 points
- Real-world example: Claude for Excel
- Bottom line: Skills + MCP + Programmatic Calling = scalable agent architecture

## Subsequent Slide Renumbering

All slides from the original Slide 19 onward were renumbered:
- Slide 19 → Slide 20 (Real Organizations, Real Results)
- Slide 20 → Slide 21 (The $4.2 Billion Question)
- Slide 21 → Slide 22 (Karpathy's Reality Check)
- Slide 22 → Slide 23 (Common Failure Modes)
- Slide 23 → Slide 24 (The Widening Gap)
- Slide 24 → Slide 25 (The Compounding Effect)
- Slide 25 → Slide 26 (The Four Imperatives)
- Slide 26 → Slide 27 (Imperative 1 - Governance)
- Slide 27 → Slide 28 (Imperative 2 - Process Optimization)
- Slide 28 → Slide 29 (Imperative 3 - Data Quality)
- Slide 29 → Slide 30 (Imperative 4 - Change Management)
- Slide 30 → Slide 31 (The 2026 Imperative)
- Slide 31 → Slide 32 (What Success Looks Like)
- Slide 32 → Slide 33 (Key Takeaways)
- Slide 33 → Slide 34 (Your Research Agent Example)
- Slide 34 → Slide 35 (Questions?)
- Slide 35 → Slide 36 (Thank You)

## Updated Deck Stats

- **Total main slides**: 36 (was 35)
- **Total backup slides**: 7 (unchanged)
- **Total slides**: 43 (was 42)
- **Estimated presentation time**: 52-57 minutes (was 50-55 minutes)

## Key Improvements

1. **Completeness**: Now covers all three major efficiency breakthroughs (Skills, Tool Search Tool, Programmatic Tool Calling)
2. **Clarity**: Separates context efficiency from execution efficiency for easier understanding
3. **Verified metrics**: All numbers sourced from official Anthropic engineering blog (November 2025)
4. **Business framing**: Clear before/after comparison showing why 2026 agents scale where 2024 agents struggled
5. **Integration story**: Shows how Skills, MCP, and Programmatic Tool Calling work together

## Research Sources Used

All research data saved to `/repo/dossier/research/sources/`:
- `2026-02-12_agent-skills_search_03.json` - Programmatic tool calling basics
- `2026-02-12_agent-skills_research_02.json` - Technical examples and code
- `2026-02-12_anthropic-advanced-tool-use.md` - Complete Anthropic article with verified metrics

Comprehensive synthesis report: `/repo/dossier/output/reports/2026-02-12_agent-skills-mcp-ptc-analysis.md`

## Next Steps

Consider reviewing:
- Slide 34 (Your Research Agent Example) to ensure it aligns with the new framing of Skills + MCP + Programmatic Calling
- Backup slides to see if any additional technical details should be added about Tool Search Tool or Agent Skills
