# Slide Deck Addition - Task Planning and Decomposition

## Date: February 12, 2026

## New Slide Added

### Slide 14: Task Planning and Decomposition

**Location**: Inserted after Slide 13 ("Why the ReAct Loop Matters"), before the MCP section

**Purpose**: Explains how agents break down complex goals into manageable subtasks and track progress through TODO lists

## Slide Content Summary

### The Planning Challenge
Demonstrates that complex user requests (like "Refactor the authentication module and ensure all tests pass") cannot be completed in a single action and require systematic breakdown.

### Agent Planning Process

**1. Decompose into subtasks**
- Shows transformation from high-level goal to concrete action items
- Example with 7 specific steps for authentication refactoring

**2. Track progress with TODO lists**
- Explains state tracking: pending → in_progress → completed
- Benefits: Prevents forgetting steps, provides transparency
- Critical for multi-hour workflows

**3. Adapt plan based on observations**
- Shows how plans evolve as agents learn more
- Examples: Test failures trigger new tasks, discovered dependencies get added
- Dynamic adaptation based on real-world observations

### Why This Matters
- Complex tasks require 10-20+ steps
- Agents maintain perfect state (humans forget details)
- Task lists make agent reasoning observable
- Enables recovery if workflow is interrupted

## Rationale for Placement

**Position in deck**: After ReAct loop explanation, before integration/MCP section

**Logic**:
1. Slide 12-13 introduce the ReAct loop (THOUGHT → ACTION → OBSERVATION)
2. **NEW Slide 14 shows how this loop applies to multi-step tasks**
3. Slides 15+ discuss integration (MCP) and efficiency (Skills, Programmatic Tool Calling)

This creates a natural progression:
- **What**: ReAct loop is the fundamental pattern
- **How**: Task planning shows how agents use ReAct for complex goals
- **Infrastructure**: MCP/Skills/PTC provide the tooling to execute efficiently

## Subsequent Slide Renumbering

All slides from the original Slide 14 onward were renumbered +1:
- Original Slide 14 → New Slide 15 (The Integration Problem)
- Original Slide 15 → New Slide 16 (MCP: The Solution)
- Original Slide 16 → New Slide 17 (MCP Architecture)
- Original Slide 17 → New Slide 18 (MCP Business Impact)
- Original Slide 18 → New Slide 19 (Context Efficiency)
- Original Slide 19 → New Slide 20 (Execution Efficiency)
- ... (all subsequent slides +1)
- Original Slide 36 → New Slide 37 (Thank You)

## Updated Deck Stats

- **Total main slides**: 37 (was 36)
- **Total backup slides**: 7 (unchanged)
- **Total slides**: 44 (was 43)
- **Estimated presentation time**: 54-59 minutes (was 52-57 minutes)

## Key Benefits of This Addition

1. **Addresses gap**: The deck explained the ReAct loop but didn't show how agents handle multi-step workflows
2. **Business relevance**: Non-technical leaders understand TODO lists and project planning
3. **Observable reasoning**: Emphasizes transparency—users can see what the agent is doing
4. **Practical framing**: Uses concrete example (authentication refactoring) rather than abstract concepts
5. **State management**: Explains how agents maintain context over long-running tasks

## Connection to Other Slides

**Reinforces**:
- Slide 5 (Three Pillars): Persistence pillar—maintains state over time
- Slide 12-13 (ReAct Loop): Shows ReAct in action for complex workflows
- Slide 10 (L2-L3 Autonomy): Human can review TODO list and intervene

**Sets up**:
- Slide 19-20 (Context/Execution Efficiency): Task decomposition creates need for efficient tool orchestration
- Slide 35 (Research Agent Example): Research agents use iterative planning with TODO tracking

## Presenter Notes

**Key talking points**:
- "This is how agents handle requests that can't be done in one step"
- "You can actually see the agent's plan—it's not a black box"
- "When interrupted, the agent knows exactly where it left off"
- "This is project management, but the agent does it automatically"

**Audience engagement**:
- Ask: "How many project steps do you forget when you get interrupted?"
- Relate: "This is like your daily checklist, but the agent maintains it perfectly"
- Emphasize: "Transparency matters—you can supervise the agent's plan"

## Files Modified

- `/repo/dossier/output/reports/2026-02-09_ai_agents_talk_slides.md`
  - Added new Slide 14
  - Renumbered all subsequent slides (14→15, 15→16, ... 36→37)
  - Updated total slide count and time estimate
