# Early AI Agent Definitions: Academic Foundations with Citations

**Date**: February 9, 2026
**Purpose**: Authoritative academic definitions of AI agents with proper citations
**Use**: Establish credibility and grounding for business talk on agents

---

## The Canonical Definitions: 1990s Foundations

### 1. Russell & Norvig (1995) - The Foundational Definition

**Citation**:
Russell, S. J., & Norvig, P. (1995). *Artificial Intelligence: A Modern Approach*. Prentice Hall.

**Definition**:
> "An **agent** is anything that can be viewed as perceiving its **environment** through **sensors** and acting upon that environment through **effectors**."

**Key Concepts Introduced**:
- **Agent**: The autonomous entity
- **Environment**: The world in which the agent operates
- **Sensors**: How the agent perceives (cameras, microphones, APIs, data streams)
- **Effectors** (later called "actuators"): How the agent acts (motors, displays, API calls, commands)

**Agent Function**: Maps perceptual history to actions
- Input: Sequence of percepts (what the agent has sensed)
- Output: Action to perform

**Significance**:
- This is THE definition that established agent terminology in AI
- *AI: A Modern Approach* became the standard textbook for AI courses worldwide
- Simple and general enough to encompass software agents, robots, and LLM-based systems

**Modern Application**:
- **LLM agents**: Sensors = reading files, API responses, user input; Effectors = writing files, calling APIs, generating responses
- **Chatbots**: Sensors = user text; Effectors = generated text
- **Coding agents**: Sensors = codebase reading, test results; Effectors = writing code, running commands

---

### 2. Wooldridge & Jennings (1995) - The Rigorous Computer Science Definition

**Citation**:
Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *The Knowledge Engineering Review*, 10(2), 115-152. https://doi.org/10.1017/S0269888900008122

**Definition**:
An agent is characterized by the following properties:

1. **Autonomy**: Agents operate without direct human intervention and have control over their actions and internal state

2. **Social ability**: Agents interact with other agents (and possibly humans) via some kind of agent-communication language

3. **Reactivity**: Agents perceive their environment and respond in a timely fashion to changes that occur in it

4. **Pro-activeness**: Agents do not simply act in response to their environment; they are able to exhibit goal-directed behavior by taking the initiative

**Extended Characteristics** (from their taxonomy):
- **Mobility**: Ability to move around an environment (relevant for software agents moving between hosts)
- **Veracity**: Agent will not knowingly communicate false information
- **Benevolence**: Agent does not have conflicting goals and will always try to do what is asked
- **Rationality**: Agent will act to achieve its goals and will not prevent goals from being achieved

**Significance**:
- Established the formal multi-agent systems (MAS) research field
- Provided a framework for distinguishing "true" agents from simple programs
- Emphasized that agency is not just about automation—it's about autonomy plus goal-directedness

**Modern Application**:
- **Autonomy**: Claude Code deciding what files to read without explicit instruction
- **Social ability**: Multi-agent systems where specialized agents coordinate (e.g., research agent + coding agent + testing agent)
- **Reactivity**: Agent responding to test failures by debugging
- **Pro-activeness**: Agent proactively identifying code smells and suggesting refactoring

---

### 3. Franklin & Graesser (1997) - The Comprehensive Synthesis

**Citation**:
Franklin, S., & Graesser, A. (1997). Is it an agent, or just a program? A taxonomy for autonomous agents. In J. P. Müller, M. J. Wooldridge, & N. R. Jennings (Eds.), *Intelligent Agents III Agent Theories, Architectures, and Languages* (pp. 21-35). Springer.

Also published as:
Franklin, S., & Graesser, A. (1996). Is it an agent, or just a program? *Proceedings of the Third International Workshop on Agent Theories, Architectures, and Languages*. Available at: https://cse-robotics.engr.tamu.edu/dshell/cs631/papers/franklingraesser96agents.pdf

**Definition**:
> "An **autonomous agent** is a system situated within and a part of an environment that senses that environment and acts on it, over time, in pursuit of its own agenda and so as to effect what it senses in the future."

**Key Elaborations**:

**"Over time"**: This is critical—agents operate continuously or episodically over extended periods, not just in response to single inputs

**"In pursuit of its own agenda"**: Agents have goals or purposes that drive behavior, not just reacting to stimuli

**"So as to effect what it senses in the future"**: Agents create feedback loops—their actions change the environment, which changes future perceptions

**Franklin & Graesser's Taxonomy of Agents**:

| Type | Biological | Robotic | Computational | Softbot |
|------|------------|---------|---------------|---------|
| **Reactivity** | ✓ | ✓ | ✓ | ✓ |
| **Autonomy** | ✓ | ✓ | ✓ | ✓ |
| **Goal-oriented** | ✓ | ✓ | ✓ | ✓ |
| **Temporally continuous** | ✓ | ✓ | Variable | Variable |
| **Communicative** | ✓ | Some | Some | ✓ |
| **Learning/adaptive** | ✓ | Some | Some | Some |
| **Mobile** | ✓ | Some | N/A | Some |
| **Flexible** | ✓ | Some | Some | Some |
| **Character** | ✓ | Some | N/A | Some |

**Their Test**: "Is it an agent, or just a program?"
- If it only processes input → output once, it's a program
- If it operates over time with goals and creates feedback loops, it's an agent

**Significance**:
- Most comprehensive early definition
- Emphasized temporal dimension (agents operate over time)
- Distinguished agents from simple programs through feedback loops
- Provided a taxonomy for classifying different types of agents

**Modern Application**:
- **"Over time"**: Claude Code working on a multi-day refactoring project, maintaining state across sessions
- **"Own agenda"**: Agent given goal "improve test coverage to 80%" and autonomously deciding what tests to write
- **"Effect what it senses"**: Agent writes code → runs tests → observes failures → writes fixes → runs tests again (feedback loop)

---

### 4. Maes (1995) - The Interactive System Perspective

**Citation**:
Maes, P. (1995). Artificial life meets entertainment: Life like autonomous agents. *Communications of the ACM*, 38(11), 108-114. https://doi.org/10.1145/219717.219808

Also:
Maes, P. (1994). Agents that reduce work and information overload. *Communications of the ACM*, 37(7), 30-40.

**Definition**:
> "Autonomous agents are **computational systems** that **inhabit some complex dynamic environment**, **sense** and **act autonomously** in this environment, and by doing so realize a set of goals or tasks for which they are designed."

**Maes' Key Contributions**:

1. **Interface agents**: Agents that collaborate with users to help them with tasks (precursor to modern AI assistants)

2. **Learning from observation**: Agents learn by watching users perform tasks, then automate those tasks

3. **Personalization**: Agents adapt to individual user preferences and habits

**Four Key Properties of Maes' Agents**:
- **Autonomy**: Operate without constant user direction
- **Competence**: Must be able to accomplish useful tasks
- **Responsiveness**: React to changes in environment in timely manner
- **Trust**: Users must trust the agent to act on their behalf

**Significance**:
- Early focus on practical software agents (vs. theoretical or robotic agents)
- Emphasized human-agent collaboration (not replacement)
- Pioneered "learning by demonstration" approaches

**Modern Application**:
- **Interface agents**: Claude Cowork organizing files based on observing user patterns
- **Learning from observation**: Agents that learn codebase conventions by reading existing code
- **Personalization**: Agents that adapt to developer's preferred coding style
- **Trust**: Critical for agent adoption—users must trust agents with consequential actions

---

### 5. Brustoloni (1991) - Early Practical Definition

**Citation**:
Brustoloni, J. C. (1991). *Autonomous Agents: Characterization and Requirements*. Carnegie Mellon Technical Report CMU-CS-91-204.

**Definition**:
> "**Autonomous agents** are systems capable of autonomous, purposeful action in the real world."

**Key Characteristics**:
- **Purposeful**: Actions are goal-directed, not random
- **In the real world**: Agents must interact with actual environments, not just simulations
- **Autonomous**: Operate without constant external control

**Significance**:
- One of the earliest formal definitions
- Emphasized practical, real-world operation
- Influenced later robotics and autonomous systems research

---

### 6. Hayes-Roth (1995) - The Reasoning-Centric View

**Citation**:
Hayes-Roth, B. (1995). An architecture for adaptive intelligent systems. *Artificial Intelligence*, 72(1-2), 329-365.

**Definition**:
Agents must engage in **reasoning** during action selection. Agent architecture allows for both:
- **Reflex actions**: Immediate responses to stimuli (no deliberation)
- **Planned actions**: Deliberative reasoning about goals, consequences, and strategy

**Agent Control Loop**:
1. **Perceive**: Gather information from environment
2. **Interpret**: Make sense of perceptions in context of goals
3. **Evaluate**: Assess current state relative to goals
4. **Plan**: Decide on actions to achieve goals
5. **Execute**: Carry out selected actions
6. **Monitor**: Track execution and outcomes

**Significance**:
- Emphasized cognitive/reasoning aspects of agency
- Showed agents need both reactive and deliberative capabilities
- Influenced hybrid agent architectures (reactive + planning layers)

**Modern Application**:
- **ReAct pattern**: Modern implementation of Hayes-Roth's reflex + planned actions
  - Thought = Planning/Evaluation
  - Action = Execution
  - Observation = Perception/Monitoring
- **LLM agents**: Natural language reasoning provides the "interpret" and "plan" steps

---

### 7. IBM (1995) - The Enterprise Perspective

**Citation**:
IBM Corporation. (1995). *Intelligent Agents Strategy White Paper*. IBM Technical Report.

**Definition**:
> "**Intelligent agents** are software entities that carry out some set of operations on behalf of a user or another program with some degree of independence or autonomy, and in so doing, employ some knowledge or representation of the user's goals or desires."

**Key Enterprise Requirements**:
- **Delegation**: Agent acts on behalf of someone else
- **Knowledge of user goals**: Agent understands what user wants to achieve
- **Independence**: Operates without constant supervision
- **Interoperability**: Works with other systems and agents

**Significance**:
- First major corporate definition focused on business value
- Emphasized delegation and user goals (not just technical autonomy)
- Influenced enterprise software agent development

**Modern Application**:
- **Business agents**: Salesforce AI agents acting on behalf of sales reps
- **User goals**: Agent knows "increase sales" vs. "generate report" require different strategies
- **Delegation model**: Anthropic Cowork positioning as "AI you delegate to"

---

## The Three Pillars Synthesis: Why These Definitions Matter Today

### The Common Thread Across All Definitions

Despite different emphases, all early definitions converge on **three core properties**:

#### 1. Autonomy
**Academic foundation**:
- Russell & Norvig: Agent has control over its own actions
- Wooldridge & Jennings: Operates without direct human intervention
- Franklin & Graesser: Pursues its own agenda
- Maes: Acts without constant user direction

**Modern interpretation**:
Agent decides *how* to achieve goals without step-by-step human instruction.

**Example**:
- Non-agent: "Read file X, extract field Y, write to database Z"
- Agent: "Get customer data into the database" (agent decides which files to read, how to extract, error handling, validation)

---

#### 2. Goal-Directedness
**Academic foundation**:
- Russell & Norvig: Agent function maps percepts to actions toward a goal
- Wooldridge & Jennings: Pro-activeness—exhibit goal-directed behavior
- Franklin & Graesser: Pursues its own agenda
- Hayes-Roth: Plans actions to achieve goals

**Modern interpretation**:
Agent has high-level objectives it works toward, breaking them into sub-tasks.

**Example**:
- Non-agent: Responds to "What's in this file?" with contents
- Agent: Given goal "improve code quality," proactively identifies issues, suggests fixes, implements changes, validates

---

#### 3. Persistence (Temporal Continuity)
**Academic foundation**:
- Franklin & Graesser: Operates "over time"
- Maes: Inhabits environment continuously
- Hayes-Roth: Continuous control loop (perceive → plan → execute → monitor)

**Modern interpretation**:
Agent maintains state across interactions and learns from outcomes.

**Example**:
- Non-agent: Each chat message is independent
- Agent: Remembers previous interactions, builds on past work, refines approach based on earlier failures

---

## Why LLMs Work for Agents (Despite Not Being Envisioned)

### The 1990s Assumption: Agents Would Be Rule-Based or Symbolic

Early agent researchers assumed agents would use:
- **Symbolic reasoning**: Explicit rules and logic
- **Planning algorithms**: Search through state spaces
- **Knowledge bases**: Structured facts and relationships

**Example 1990s Agent Architecture**:
```
IF sensor_reading > threshold THEN
  consult_knowledge_base(sensor_type)
  generate_plan(goal, current_state)
  execute_action_sequence(plan)
```

**Why this was hard**:
- Brittle—broke in novel situations
- Required hand-coding all knowledge
- Struggled with ambiguity and context
- Didn't scale to open-ended problems

---

### What LLMs Brought: Natural Language Reasoning

LLMs satisfy agent requirements in unexpected ways:

**1. Autonomy through Next-Token Prediction**
- LLMs generate action sequences without explicit programming
- Given context + goal, they infer appropriate actions
- Self-correction through iterative generation

**2. Goal-Directedness through Prompting**
- System prompts encode agent goals
- LLMs decompose high-level goals into sub-tasks naturally
- Chain-of-thought reasoning mirrors planning

**3. Persistence through Context Windows + External Memory**
- Long context windows (100K-1M tokens) maintain state
- External memory (vector databases, file systems) extend beyond context limits
- RAG (Retrieval-Augmented Generation) accesses relevant past information

**4. Perception through Multimodality**
- Vision models process images/screenshots
- Audio models process speech
- Combined with text for comprehensive environmental awareness

**5. Action through Tool Calling**
- Function calling lets LLMs execute code
- MCP lets LLMs interact with any tool
- Code generation lets LLMs create complex action sequences

---

### Why This Works: Language as Universal Interface

**The key insight**: Natural language is a near-universal interface to human knowledge and tools.

**1990s assumption**:
- Agents need custom sensors for each domain
- Each environment requires specialized perception/action modules

**LLM reality**:
- APIs documented in natural language → LLMs can learn to use them
- Codebases written in natural language (comments, variable names, docs) → LLMs can understand them
- User goals expressed in natural language → LLMs can interpret them

**Example**:
Traditional agent to use Salesforce API:
```python
# Hard-coded knowledge of Salesforce API
def create_opportunity(name, amount, stage):
    client = SalesforceClient()
    client.opportunities.create({
        'Name': name,
        'Amount': amount,
        'StageName': stage
    })
```

LLM agent:
```
User: "Create a sales opportunity for Acme Corp, $50K, at proposal stage"

LLM:
1. Reads Salesforce API documentation (in natural language)
2. Understands the task (in natural language)
3. Generates appropriate API call
4. Executes and handles response
```

No hard-coding required—LLM learns from documentation just like humans do.

---

### The Unexpected Emergence: Reasoning Without Symbolic Logic

**1990s expectation**: Agents reason through formal logic
- Predicate calculus
- Production rules
- Theorem proving

**LLM reality**: Agents reason through language
- Chain-of-thought: "Let me think step by step..."
- Self-reflection: "That approach didn't work because..."
- Planning: "To achieve X, I need to first do Y, then Z"

**Why language-based reasoning works**:
- Trained on human reasoning traces (Stack Overflow, academic papers, GitHub issues)
- Learned reasoning patterns implicitly through massive data
- Natural language is expressive enough to capture complex reasoning

**Example - Debugging**:

Traditional symbolic agent:
```
IF test_fails(test_name) THEN
  analyze_stack_trace(test_name)
  IF error_type == "null_pointer" THEN
    apply_rule_34()  # Hard-coded fix pattern
```

LLM agent:
```
Thought: "The test is failing with a null pointer exception on line 42.
         Let me read that line... it's accessing user.email without
         checking if user is null. I should add a null check before
         accessing email. Let me verify this won't break other code..."

Action: Read surrounding code context
Observation: No other null checks in this function
Thought: "I should add a guard clause at the function start"
Action: Insert null check
```

The LLM reasons in natural language about the problem just like a human developer would.

---

## The Bottom Line: Why Academic Definitions Still Matter

### For Your Talk

**1. Establishes Credibility**
- Grounds "AI agents" in 30+ years of research
- Shows this isn't just Silicon Valley hype
- Academic citations give business leaders confidence

**2. Provides Clear Framework**
- Three pillars (autonomy, goal-directedness, persistence) are simple to explain
- Helps distinguish real agents from marketing claims
- Enables evaluation of vendor offerings

**3. Explains Why Now**
- LLMs satisfy classic agent requirements in new ways
- Tool calling = effectors
- Natural language = reasoning layer
- This moment is convergence of old ideas + new capabilities

**4. Sets Realistic Expectations**
- 1990s researchers knew agency was hard
- Modern agents have same limitations (uncertainty, errors, need for oversight)
- Knowing the history helps avoid hype-driven mistakes

---

## Quick Reference: Citation Format for Talk

**For slides**:
- Russell & Norvig (1995): "Anything that perceives environment through sensors and acts through effectors"
- Wooldridge & Jennings (1995): Autonomy + Goal-directedness + Social ability + Reactivity
- Franklin & Graesser (1997): "System that acts over time in pursuit of its own agenda"

**For speaker notes**:
- Full citations provided above for each definition
- Academic papers available for fact-checking
- Can cite specific pages/sections if needed for Q&A

---

## Recommended Citation Style for Talk

**When introducing definitions**:

> "The concept of AI agents isn't new. In 1995, Stuart Russell and Peter Norvig—in what became the standard AI textbook—defined an agent as 'anything that perceives its environment through sensors and acts through effectors.' This simple definition has stood the test of time."

**When establishing three pillars**:

> "Across all the academic definitions from the 1990s—Russell & Norvig, Wooldridge & Jennings, Franklin & Graesser—three core properties emerge consistently: autonomy, goal-directedness, and persistence over time."

**When connecting to LLMs**:

> "Here's what's remarkable: these researchers in the 1990s envisioned agents that would use symbolic logic and hard-coded rules. They never anticipated that language models trained on internet text would be the technology that finally makes practical agents possible. LLMs satisfy all the classic agent requirements, just in completely unexpected ways."

---

**Document Status**: Complete compilation of early AI agent definitions with full citations
**Primary Sources**: 7 foundational academic papers (1991-1997)
**Modern Relevance**: Explains how LLMs fulfill classic agent requirements
