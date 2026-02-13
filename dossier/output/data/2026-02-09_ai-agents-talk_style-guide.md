# AI Agents Talk: Style Guide

**Date**: February 9, 2026
**Purpose**: Visual style guide for 60-minute business presentation on AI agents
**Audience**: Business leaders with low technical background
**Design Philosophy**: Warm Research Companion (Claude/Anthropic-inspired)

---

## Design Philosophy

### Core Aesthetic: "Thoughtful Research Study"

This presentation should feel like **considered insight from a trusted research companion**, not a breathless tech pitch or cold corporate briefing.

**Key Principles:**
- **Warm and inviting**, not cold corporate
- **Generous whitespace** (calm confidence, not cluttered urgency)
- **Editorial quality** (considered insight, not breathless hype)
- **Professional warmth** (serious work in a human environment)

**Tone Shift:**
- From "High-stakes executive briefing" → "Thoughtful research presentation"
- From "You must act now!" → "Here's what considered leaders should understand"
- From "Cold tech authority" → "Warm professional insight"

---

## Color Palette

### Primary Colors

| Color | Hex | Usage |
|-------|-----|-------|
| **Warm Cream Background** | `#FAF8F5` | Main slide backgrounds |
| **Deep Forest Green** | `#2D5A45` | Primary accent, key headlines, important frameworks |
| **Forest Green Hover** | `#234A38` | Hover states, darker emphasis |
| **Rich Charcoal** | `#1A1A1A` | Primary text, headlines |

**Why These Work:**
- Cream background reduces eye strain, feels approachable not clinical
- Forest green = natural authority without corporate coldness (very Claude/Anthropic)
- Charcoal = clarity without harshness

### Secondary/Accent Colors

| Color | Hex | Usage |
|-------|-----|-------|
| **Muted Purple** | `#6B5B7A` | Academic citations, supporting frameworks, tags |
| **Terracotta Warm** | `#C4785A` | Key statistics, "aha moments", important callouts |
| **Olive Success** | `#3D7A5A` | Positive business outcomes (99.5% uptime, $4.2B) |
| **Amber Warning** | `#B8863B` | Caution, limitations, Karpathy's error rates |
| **Muted Red** | `#A54A4A` | Critical concerns, security risks, failure modes |

### Supporting Neutrals

| Color | Hex | Usage |
|-------|-----|-------|
| **Surface White** | `#FFFFFF` | Cards, elevated panels, diagram nodes |
| **Muted Surface** | `#F5F2EE` | Secondary panels, table backgrounds |
| **Border** | `#E8E4DE` | Dividers, card borders, subtle separation |
| **Text Secondary** | `#4A4A4A` | Body text, descriptions |
| **Text Muted** | `#7A7A7A` | Citations, metadata, timestamps |

---

## Typography

### Font Families

**Headlines:** Source Serif 4 (600 weight)
- Warm, editorial quality
- Conveys thoughtfulness and credibility
- Use for: Slide titles, section headers, major claims

**Body Text:** Inter (400-500 weight)
- Clean, highly legible
- Excellent for extended reading
- Use for: Body text, bullet points, labels

**Technical/Code:** JetBrains Mono
- Use for: ReAct loop examples, MCP code snippets
- Sparingly—only when showing actual code

### Type Scale

| Element | Font | Size | Weight | Usage |
|---------|------|------|--------|-------|
| **Main Title** | Source Serif 4 | 64pt | 600 | Title slide headline |
| **Slide Headline** | Source Serif 4 | 44-48pt | 600 | Standard slide titles |
| **Subheadline** | Source Serif 4 | 36pt | 600 | Section dividers, act breaks |
| **Large Stat** | Source Serif 4 | 160pt | 600 | Big numbers ($4.2B, 99.5%) |
| **Body Text** | Inter | 24-28pt | 400 | Primary slide content |
| **Supporting Text** | Inter | 20-22pt | 400 | Diagram labels, context |
| **Citations** | Inter | 18-20pt | 400 | Source attributions |
| **Metadata** | Inter | 16-18pt | 400 | Dates, secondary info |

### Typography Guidelines

- Headlines use serif for warmth and editorial distinction
- Body text uses sans-serif for clarity
- Generous line-height (1.5-1.6) for comfortable reading
- Avoid all-caps except for small labels
- Use font weight and color, not just size, for hierarchy

---

## Spacing & Layout

### Spacing System (4px grid)

| Token | Value | Usage |
|-------|-------|-------|
| **Tight** | 8px | Internal padding, small gaps |
| **Medium** | 16-24px | Between related elements |
| **Large** | 32-48px | Between major sections |
| **Margins** | 64px | Slide edges (generous breathing room) |

### Layout Principles

- **Maximum content width**: 1000px centered (comfortable margins on 1920px displays)
- **Single idea per slide**: Content is dense—avoid overcrowding
- **Left-aligned text**: Easier scanning than centered (except title slides)
- **Visual hierarchy**: Large headline → supporting visual → concise body text
- **Generous breathing room**: Don't crowd elements—provide mental and visual space

---

## Slide Templates

### Title Slide

```
[Cream background #FAF8F5]
[Top accent bar, 6px height, forest green #2D5A45]

[Source Serif 4, 64pt, charcoal #1A1A1A]:
AI Agents: From Suggestion to Execution

[Inter, 28pt, secondary text #4A4A4A]:
Understanding the 2026 Imperative

[Inter, 20pt, muted #7A7A7A, bottom right]:
[Your Name] | February 9, 2026
```

### Section Divider (Act Breaks)

```
[Cream background with subtle muted surface gradient]
[Large "02" in translucent forest green, huge background element]

[Source Serif 4, 48pt, charcoal]:
The Spectrum of Autonomy

[Inter, 24pt, secondary]:
Understanding the grey zone where real business value lives

[Subtle horizontal border in #E8E4DE below text]
```

### Standard Content Slide

```
[Cream background]

[Source Serif 4, 44pt, charcoal]:
Slide Headline Goes Here

[Body content in Inter, 24-28pt, secondary #4A4A4A]
• Bullet points with 24px spacing between items
• Generous line-height (1.5-1.6)
• Use terracotta #C4785A for key highlights

[Visual element: diagram, table, or image]

[Citation: Inter, 18pt, muted purple #6B5B7A, bottom]
Source attribution here
```

### Framework Slide (5-Level Autonomy)

```
[Cream background]

[Source Serif 4, 44pt, charcoal]:
Not All "Agents" Are Created Equal

[Horizontal spectrum bar visual]
  • Background: muted surface #F5F2EE
  • Gradient overlay: #7A7A7A → forest green #2D5A45
  • Markers for L1-L5 in forest green
  • Callout boxes: white surface with #E8E4DE borders
  • Current systems highlighted in terracotta #C4785A

[Inter, 18pt, muted purple #6B5B7A]:
Knight First Amendment Institute
```

### Big Stat Slide (Positive Outcome)

```
[Cream background]

[Source Serif 4, 160pt, olive success #3D7A5A]:
$4.2B

[Inter, 32pt, charcoal]:
Annual waste reduction through supply chain optimization

[Inter, 24pt, secondary #4A4A4A]:
Walmart | 500M data points/day | 94% prediction accuracy

[Small visual accent: forest green dot or line element]
```

### Limitation/Warning Slide (Karpathy)

```
[Cream background with subtle amber tint at bottom]

[Source Serif 4, 44pt, amber #B8863B]:
20% Error Rate → 32% Success

[Inter, 26pt, charcoal]:
Why L5 autonomy isn't ready for mission-critical work

[Visual equation in muted tones]:
0.8 × 0.8 × 0.8 × 0.8 × 0.8 = 0.328
[Highlight 32% failure in amber]

[Inter, 18pt, muted #7A7A7A]:
Andrej Karpathy | Agent Timeline Analysis
```

### Quote/Citation Slide (Russell & Norvig)

```
[Cream background]

[Vertical accent bar on left edge, 8px width, muted purple #6B5B7A]

[Source Serif 4 italic, 32pt, charcoal, indented]:
"An agent is anything that can be viewed as perceiving
its environment through sensors and acting upon that
environment through effectors"

[Inter, 20pt, muted purple]:
Russell & Norvig (1995) | Artificial Intelligence: A Modern Approach
```

---

## Diagram Style Guide

### General Diagram Principles

**Color Usage:**
- **Backgrounds**: White surfaces (`#FFFFFF`) on cream canvas
- **Primary elements**: Forest green (`#2D5A45`) for main nodes/paths
- **Highlights**: Terracotta (`#C4785A`) for "current step" or emphasis
- **Supporting**: Muted purple (`#6B5B7A`) for secondary elements
- **Connectors**: Forest green arrows, 3px weight, rounded corners
- **Text**: Charcoal (`#1A1A1A`) for labels

**Visual Style:**
- Rounded corners (4px radius) on all rectangles
- 3px stroke weight for arrows and borders
- White surface cards with subtle borders (`#E8E4DE`)
- Generous padding inside nodes (16-24px)

### Specific Diagram Styles

#### 5-Level Autonomy Spectrum

```
[Horizontal bar]
Background: Muted surface #F5F2EE
Gradient fill: Grey (#7A7A7A) → Forest Green (#2D5A45)
Markers: Forest green dots with labels

Current systems positioned:
• ChatGPT (L1): Grey marker
• Cowork (L2-L3): Amber marker
• Claude Code (L3-L4): Terracotta marker
• Hypothetical L5: Forest green marker

Labels: Inter 22pt, charcoal
```

#### ReAct Loop (Circular Flow)

```
Three nodes in circular arrangement:
THOUGHT → ACTION → OBSERVATION → (back to THOUGHT)

Nodes: White circles, forest green border (4px)
Arrows: Forest green, curved, 3px
Active step: Terracotta glow/fill
Labels: Inter 24pt, charcoal

Example callout box:
• White surface background
• Border in #E8E4DE
• Example text in secondary #4A4A4A
```

#### MCP Architecture (Three Columns)

```
[Clients] | [Protocol] | [Servers]

Columns:
• White surface cards
• Forest green headers (background #2D5A45, white text)
• Border in #E8E4DE
• Connecting arrows in forest green
• M×N vs M+N math highlighted in terracotta

Header: Inter 24pt semi-bold
Content: Inter 20pt
```

---

## Data Visualization

### Tables

**Header Row:**
- Background: Muted surface (`#F5F2EE`)
- Text: Forest green (`#2D5A45`)
- Font: Inter 22pt semi-bold

**Body Rows:**
- Alternating: White and cream (`#FAF8F5`)
- Text: Charcoal (`#1A1A1A`)
- Font: Inter 20pt

**Borders:**
- Subtle borders in `#E8E4DE`
- 1px stroke weight

**Key Cells:**
- Background: Terracotta highlight for important data
- Bold text for emphasis

### Before/After Comparisons

**Split Screen:**
- Left (Before): Muted grey tones, secondary text
- Right (After): Forest green accent, primary text
- Arrow between: Terracotta, bold

### Success Metrics

**Large Numbers:**
- Color: Olive success green (`#3D7A5A`)
- Font: Source Serif 4, 120-160pt

**Context Text:**
- Color: Charcoal/secondary
- Font: Inter 28-32pt

### Warning Metrics

**Large Numbers:**
- Color: Amber (`#B8863B`)
- Font: Source Serif 4, 120-160pt

**Critical Context:**
- Color: Muted red (`#A54A4A`) for critical items
- Font: Inter 28-32pt

---

## Animation & Transitions

### Philosophy: Minimal, Calm

All animations should support "calm confidence"—no flashy movements or distractions.

### Slide Transitions

- **Type**: Simple fade
- **Duration**: 300ms
- **Easing**: ease-out
- **Never**: Slide wipes, zooms, flips, bounces

### Build Animations

**Sequential Bullet Points:**
- Fade in (250ms)
- Subtle upward slide (8px) as elements appear
- 150ms stagger between items

**Diagram Walkthroughs:**
- Gentle glow in terracotta on active element
- Fade in supporting callouts (250ms)
- Smooth color transitions (200ms)

**Never:**
- Bounce effects
- Fly-in animations
- Spinning/rotating elements
- Sound effects

---

## Special Slide Types

### Academic Grounding (Russell & Norvig, Citations)

**Visual Treatment:**
- Muted purple vertical accent bar (8px, left edge)
- Serif italic for quotes (32pt)
- White or cream background
- Generous left margin/indentation

**Purpose:** Warm, editorial feel—academic credibility without stuffiness

### Business Outcomes (Walmart, JPMorgan, GE)

**Visual Treatment:**
- Large stat in olive success green (160pt)
- Company name in charcoal (32pt)
- Supporting metrics in secondary text (24pt)
- Optional: minimal company logo in greyscale

**Purpose:** Quantified proof—irrefutable business value

### Warnings/Limitations (Karpathy, Security Risks)

**Visual Treatment:**
- Amber primary color for headline
- Red accents for critical concerns
- Visual math/equations showing failure compounding
- "Reality Check" label in amber

**Purpose:** Temper hype with reality—build trust through honesty

### Frameworks/Models (Autonomy Levels, ReAct, MCP)

**Visual Treatment:**
- White surface cards with subtle borders
- Forest green structural elements
- Terracotta highlights for key elements
- Clean, diagram-forward layout
- Minimal text—let visuals teach

**Purpose:** Make complex concepts immediately scannable

---

## Why This Style Works

### Visual Psychology

1. **Warm cream background** = Reduces eye strain, feels approachable not clinical
2. **Forest green** = Natural authority without corporate coldness (very Claude/Anthropic)
3. **Source Serif headlines** = Editorial thoughtfulness, not tech hype
4. **Generous spacing** = "Calm confidence"—you're not rushing or anxious
5. **Terracotta accents** = Human warmth for key insights
6. **Muted purple citations** = Academic credibility without stuffiness

### Positioning

This style positions you as a **trusted research companion sharing considered insights**, not a vendor pitching urgency or a futurist preaching hype.

**It supports your core thesis:**
- Grounded in academic research (serif typography, citation styling)
- Balanced with expert perspectives (warm colors, thoughtful spacing)
- Focused on real business value (success green for outcomes)
- Honest about limitations (amber/red for warnings)

### Audience Alignment

**Business leaders with low technical background need:**
- Clarity without condescension → Clean typography, generous spacing
- Authority without intimidation → Forest green, serif headlines
- Warmth without whimsy → Cream backgrounds, terracotta accents
- Evidence without jargon → Big stats, visual frameworks

**This style delivers all of the above.**

---

## Implementation Notes

### File Format Recommendations

- **Slides**: PowerPoint, Keynote, or Google Slides
- **Diagrams**: Mermaid (.mmd) or D2 (.d2) validated with Kroki CLI
- **Fonts**: Ensure Source Serif 4 and Inter are installed/embedded

### Accessibility

- **Color contrast**: All text meets WCAG AA standards (4.5:1 minimum)
- **Font sizes**: Minimum 18pt for all text
- **Readable from distance**: Test slides from 10+ feet away
- **Reduced motion**: No essential information conveyed only through animation

### Export Settings

- **Resolution**: 1920×1080 (16:9 aspect ratio)
- **PDF export**: Embed fonts, flatten animations
- **Presentation mode**: Test on actual presentation equipment

---

## Quick Reference: Color Codes

### Primary Palette
```
Warm Cream:      #FAF8F5
Forest Green:    #2D5A45
Forest Hover:    #234A38
Charcoal:        #1A1A1A
```

### Accent Palette
```
Muted Purple:    #6B5B7A
Terracotta:      #C4785A
Olive Success:   #3D7A5A
Amber Warning:   #B8863B
Muted Red:       #A54A4A
```

### Neutrals
```
Surface White:   #FFFFFF
Muted Surface:   #F5F2EE
Border:          #E8E4DE
Text Secondary:  #4A4A4A
Text Muted:      #7A7A7A
```

---

**Document Status**: Complete style guide for talk slide design
**Source**: Adapted from Dossier UX Guide (Claude/Anthropic design system)
**Next Steps**: Create slide deck implementing this system
