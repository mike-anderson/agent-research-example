# Diagrams Needed for AI Agents Presentation

**Date**: February 9, 2026
**Presentation File**: `/repo/dossier/output/data/2026-02-09_ai_agents_talk.pptx`
**Total Slides**: 48 (35 main + 7 backup + 6 additional)
**Tool for Creation**: Gemini nanobanana + Excalidraw

---

## Diagram Requirements

### Opening Slides

#### Slide 1: Title Slide
- **Location**: Top right corner placeholder
- **Type**: Hero visual
- **Description**: Abstract visual representing the shift from suggestion to execution. Could be a simple icon showing AI→Action flow, or a stylized representation of an agent loop.
- **Style**: Warm, inviting, forest green accent color
- **Size**: Small accent graphic, not dominating

#### Slide 2: The Shift (2025 vs 2026)
- **Location**: Top right corner placeholder
- **Type**: Arrow diagram
- **Description**: Visual arrow showing progression from 2025 → 2026. Could include subtle iconography (chat bubble → gear/execution icon).
- **Colors**:
  - 2025 side: Forest green (#2D5A45)
  - 2026 side: Terracotta (#C4785A)
  - Arrow: Charcoal (#1A1A1A)
- **Style**: Clean, simple, directional

---

### Act 1: Understanding AI Agents

#### Slide 5: The Three Pillars of Agency
- **Location**: Top right corner placeholder
- **Type**: Conceptual diagram
- **Description**: Three pillars/columns representing Autonomy, Goal-Directedness, and Persistence. Could be literal pillars supporting a platform labeled "Agency" or three interconnected circles.
- **Colors**:
  - Pillars/circles: Forest green (#2D5A45)
  - Labels: Charcoal (#1A1A1A)
  - Background: Cream (#FAF8F5)
- **Style**: Clean geometric shapes, balanced composition

---

### Act 2: The Spectrum of Autonomy

#### Slide 8: 5-Level Autonomy Framework
- **Location**: Top right corner placeholder
- **Type**: Spectrum bar with markers
- **Description**: Horizontal bar showing gradient from L1 to L5. Five markers positioned along the bar with labels.
- **Visual Structure**:
  ```
  L1 ────── L2 ────── L3 ────── L4 ────── L5
  Operator  Collaborator Consultant Approver Observer
  ```
- **Colors**:
  - Bar background: Muted surface (#F5F2EE)
  - Gradient: Grey (#7A7A7A) → Forest green (#2D5A45)
  - Markers: Forest green dots with labels
- **Style**: Horizontal linear spectrum with clear demarcation points

#### Slide 9: Autonomy Spectrum - Examples
- **Location**: Top right corner placeholder
- **Type**: Spectrum with positioned examples
- **Description**: Same spectrum bar as Slide 8, but with real systems positioned at their autonomy levels:
  - ChatGPT at L1
  - Cowork at L2-L3 boundary
  - Claude Code at L3-L4 boundary
  - Walmart at L5
- **Colors**:
  - ChatGPT marker: Grey (#7A7A7A)
  - Cowork marker: Amber (#B8863B)
  - Claude Code marker: Terracotta (#C4785A)
  - Walmart marker: Forest green (#2D5A45)
- **Style**: Annotated spectrum with callout boxes for each example

#### Slide 10: Where Does Real Business Value Live?
- **Location**: Top right corner placeholder
- **Type**: Error compounding visualization
- **Description**: Visual representation of error rates compounding across 5 steps:
  - Show 5 sequential boxes/steps
  - Each step labeled with 80% success rate
  - Final result: 32% success rate highlighted
- **Visual Structure**:
  ```
  Step 1  →  Step 2  →  Step 3  →  Step 4  →  Step 5  =  Result
  [80%]      [80%]      [80%]      [80%]      [80%]       [32%!]
  ```
- **Colors**:
  - Individual steps: Olive success (#3D7A5A) for 80%
  - Final result: Amber warning (#B8863B) for 32%
  - Arrows: Charcoal (#1A1A1A)
- **Style**: Sequential flow diagram showing progressive degradation

---

### Act 3: How Agents Work

#### Slide 12: The ReAct Loop
- **Location**: Top right corner placeholder
- **Type**: Circular flow diagram
- **Description**: Three nodes in circular arrangement showing continuous loop:
  - THOUGHT → ACTION → OBSERVATION → (back to THOUGHT)
- **Visual Structure**:
  ```
       THOUGHT
          ↓
       ACTION
          ↓
    OBSERVATION
          ↓
      (loops back)
  ```
- **Colors**:
  - Nodes: White circles (#FFFFFF) with forest green border (#2D5A45)
  - Active step: Terracotta glow (#C4785A)
  - Arrows: Forest green (#2D5A45), curved, 3px weight
  - Labels: Charcoal (#1A1A1A)
- **Style**: Circular flow with rounded corners, smooth curved arrows

#### Slide 14: The Integration Problem (M×N)
- **Location**: Top right corner placeholder
- **Type**: Integration mesh diagram
- **Description**: Show 5 AI models on left, 5 tools on right, with all 25 connection lines between them (mesh).
- **Visual Structure**:
  ```
  Models          Tools
  [M1] ─┬──────── [T1]
  [M2] ─┼─┬────── [T2]
  [M3] ─┼─┼─┬──── [T3]
  [M4] ─┼─┼─┼─┬── [T4]
  [M5] ─┴─┴─┴─┴── [T5]
  ```
- **Colors**:
  - Connection lines: Muted red (#A54A4A) showing complexity
  - Model/tool boxes: White surface (#FFFFFF) with border (#E8E4DE)
- **Style**: Chaotic mesh showing M×N complexity

#### Slide 15: MCP - The Solution (M+N)
- **Location**: Top right corner placeholder
- **Type**: Hub-and-spoke architecture
- **Description**: Show 5 AI models connecting to central MCP hub, which connects to 5 tools. Total 10 connections (M+N).
- **Visual Structure**:
  ```
  Models                      Tools
  [M1] ─┐                  ┌─ [T1]
  [M2] ─┤                  ├─ [T2]
  [M3] ─┤→→→  [MCP]  →→→├─ [T3]
  [M4] ─┤                  ├─ [T4]
  [M5] ─┘                  └─ [T5]
  ```
- **Colors**:
  - MCP hub: Forest green circle (#2D5A45)
  - Connection lines: Forest green (#2D5A45), clean and organized
  - Model/tool boxes: White surface (#FFFFFF) with border (#E8E4DE)
- **Style**: Clean hub-and-spoke showing reduction in complexity

#### Slide 16: MCP Architecture (Three-Layer)
- **Location**: Top right corner placeholder
- **Type**: Three-layer architecture diagram
- **Description**: Vertical three-layer stack showing:
  - Top: AI Models (MCP Clients) - Claude, GPT-4, Gemini
  - Middle: MCP Protocol (Universal Translator)
  - Bottom: MCP Servers - Salesforce, Calendar, Slack, GitHub
- **Visual Structure**:
  ```
  ┌──────────────────────────────┐
  │  AI Models (MCP Clients)     │
  │  Claude | GPT-4 | Gemini     │
  └──────────────┬───────────────┘
                 │ JSON-RPC
                 ↓
  ┌──────────────────────────────┐
  │      MCP Protocol            │
  │   (Universal Translator)     │
  └──────────────┬───────────────┘
                 │
                 ↓
  ┌──────────────────────────────┐
  │        MCP Servers           │
  │  Salesforce | Calendar       │
  └──────────────────────────────┘
  ```
- **Colors**:
  - Layer boxes: White surface (#FFFFFF) with forest green headers (#2D5A45)
  - Arrows: Forest green (#2D5A45), 3px weight
  - Border: #E8E4DE
- **Style**: Clean three-column vertical architecture

---

### Act 4: Business Reality

#### Slide 21: Karpathy's Reality Check (32%)
- **Location**: Top right corner placeholder
- **Type**: Error compounding visualization (similar to Slide 10 but more prominent)
- **Description**: Mathematical visualization showing:
  ```
  0.8 × 0.8 × 0.8 × 0.8 × 0.8 = 0.328

  80%  →  64%  →  51%  →  41%  →  32%
  ```
- **Colors**:
  - Initial percentages: Olive success (#3D7A5A)
  - Degrading percentages: Gradient to amber (#B8863B)
  - Final 32%: Large amber (#B8863B) highlight
- **Style**: Visual equation with degrading color gradient

#### Slide 24: The Compounding Effect
- **Location**: Top right corner placeholder
- **Type**: Two feedback loops (virtuous and vicious)
- **Description**: Two circular feedback diagrams side by side:

  **Left (Virtuous Cycle - Organization A):**
  ```
      More tools
          ↓
    More automation
          ↓
   Faster shipping
          ↓
    More revenue
          ↓
  More AI investment
          ↓
    (loops back to More tools)
  ```

  **Right (Vicious Cycle - Organization B):**
  ```
      Fewer tools
          ↓
     Manual work
          ↓
   Slower shipping
          ↓
    Less revenue
          ↓
  Less investment
          ↓
    (loops back to Fewer tools)
  ```
- **Colors**:
  - Virtuous cycle: Forest green (#2D5A45) with olive success (#3D7A5A) accents
  - Vicious cycle: Muted red (#A54A4A) with amber warning (#B8863B)
  - Arrows: Matching loop color
- **Style**: Two circular flows showing contrasting trajectories

---

## Design Guidelines for All Diagrams

### Color Palette (from style guide)
```
Primary:
- Cream background: #FAF8F5
- Forest green: #2D5A45
- Charcoal text: #1A1A1A

Accents:
- Muted purple: #6B5B7A (citations)
- Terracotta: #C4785A (key callouts)
- Olive success: #3D7A5A (positive outcomes)
- Amber warning: #B8863B (limitations)
- Muted red: #A54A4A (critical concerns)

Neutrals:
- Surface white: #FFFFFF
- Muted surface: #F5F2EE
- Border: #E8E4DE
- Text secondary: #4A4A4A
- Text muted: #7A7A7A
```

### Typography for Diagrams
- **Labels**: Inter, 20-24pt
- **Emphasized text**: Inter Semi-Bold
- **Titles within diagrams**: Source Serif 4, 24-28pt

### General Style Rules
1. **Rounded corners**: 4px radius on all rectangles
2. **Stroke weight**: 3px for arrows and borders
3. **Whitespace**: Generous padding inside nodes (16-24px)
4. **Visual hierarchy**: Use color and size, not just position
5. **Consistency**: All diagrams should feel like part of same design system

### Size Specifications
- **Corner placeholders**: Diagrams should fit in ~2.5" × 0.5" space (top right)
- **Main content diagrams**: Can be larger if replacing content area
- **Export format**: PNG or SVG at 300 DPI for crisp presentation display

---

## Production Workflow

1. **Generate with Gemini nanobanana**: Create initial diagram concepts
2. **Refine in Excalidraw**: Add hand-drawn aesthetic if desired, adjust colors
3. **Export**: PNG at 300 DPI or SVG
4. **Insert**: Replace placeholder notes in PowerPoint slides
5. **Verify**: Check colors match style guide, legible from 10+ feet

---

## Priority Order for Creation

### Phase 1: Critical for Main Talk (High Priority)
1. Slide 12: ReAct Loop (core concept)
2. Slide 8/9: 5-Level Autonomy Spectrum (framework foundation)
3. Slide 14/15: M×N vs M+N (MCP value proposition)
4. Slide 10/21: Error Compounding (Karpathy reality check)

### Phase 2: Supporting Visuals (Medium Priority)
5. Slide 2: 2025→2026 Arrow (opening hook)
6. Slide 5: Three Pillars (foundational concept)
7. Slide 24: Two Feedback Loops (widening gap)

### Phase 3: Optional Enhancements (Lower Priority)
8. Slide 1: Hero Visual (aesthetic)
9. Slide 16: Three-Layer Architecture (technical detail)

---

## Notes
- All diagrams should support the "Warm Research Companion" aesthetic from the style guide
- Avoid overly technical/cold corporate visuals
- Aim for editorial quality with generous whitespace
- Test legibility from presentation distance (10+ feet)
- Maintain consistent visual language across all diagrams
