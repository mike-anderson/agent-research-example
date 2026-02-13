# Anthropic Advanced Tool Use - Full Article

**Source**: https://www.anthropic.com/engineering/advanced-tool-use
**Published**: November 24, 2025
**Scraped**: 2026-02-12

## Key Metrics (VERIFIED)

### Token Savings with Tool Search Tool
- Traditional approach: ~72K tokens for 50+ MCP tools loaded upfront
- With Tool Search Tool: ~500 tokens (just the search tool itself)
- Total context consumption reduced from ~77K tokens to ~8.7K tokens
- **85% reduction in token usage** while maintaining access to full tool library
- Context preservation: 95% of context window preserved

### Accuracy Improvements with Tool Search Tool
- Opus 4: improved from 49% to 74% on MCP evaluations
- Opus 4.5: improved from 79.5% to 88.1% on MCP evaluations

### Programmatic Tool Calling Efficiency Gains
- **Token savings**: Average usage dropped from 43,588 to 27,297 tokens (37% reduction on complex research tasks)
- **Reduced latency**: Orchestrating 20+ tool calls in a single code block eliminates 19+ inference passes
- **Improved accuracy**:
  - Internal knowledge retrieval: 25.6% → 28.5% (improvement of 2.9 percentage points)
  - GIA benchmarks: 46.5% → 51.2% (improvement of 4.7 percentage points)

### Tool Use Examples Accuracy
- Improved accuracy from 72% to 90% on complex parameter handling (18 percentage point improvement)

## Three Beta Features (Released Nov 24, 2025)

### 1. Tool Search Tool
**Problem**: Tool definitions consuming massive context (134K tokens seen at Anthropic before optimization)
- Example: 5 servers = 58 tools consuming ~55K tokens before conversation starts
- GitHub (35 tools, ~26K tokens), Slack (11 tools, ~21K tokens), Jira (~17K tokens alone)

**Solution**: On-demand tool discovery
- Mark tools with `defer_loading: true` to make them discoverable but not initially loaded
- Claude sees only Tool Search Tool (~500 tokens) plus critical frequently-used tools
- When Claude needs capabilities, searches for relevant tools, only those get expanded into context

**When to use**:
- Tool definitions consuming >10K tokens
- Experiencing tool selection accuracy issues
- Building MCP-powered systems with multiple servers
- 10+ tools available

**Less beneficial**:
- Small tool library (<10 tools)
- All tools used frequently in every session
- Tool definitions are compact

### 2. Programmatic Tool Calling (PTC)

**Problem**: Two fundamental issues with traditional tool calling:
1. **Context pollution**: Intermediate results consume massive tokens (e.g., 10MB log file enters context even though only need summary)
2. **Inference overhead**: Each tool call requires full model inference pass - 5 tool workflow = 5 inference passes + manual synthesis

**Solution**: Claude writes Python script that orchestrates entire workflow
- Script runs in Code Execution tool (sandboxed environment)
- Script pauses when it needs results from tools
- Tool results processed by script, NOT consumed by model
- Claude only sees final output

**Example - Budget compliance check**:
- Traditional: Fetch 20 people, 20 tool calls for expenses (50-100 line items each), all 2000+ expense items enter context (50KB+), Claude manually sums/compares
- With PTC: Claude writes script that orchestrates all calls, processes data, returns only 2-3 people who exceeded budget (1KB result vs 200KB raw data)

**Efficiency gains**:
- Token savings: 37% reduction (43,588 → 27,297 tokens)
- Latency: Eliminate 19+ inference passes when orchestrating 20+ tool calls
- Accuracy: Knowledge retrieval 25.6% → 28.5%, GIA benchmarks 46.5% → 51.2%

**When to use**:
- Processing large datasets where you only need aggregates/summaries
- Multi-step workflows with 3+ dependent tool calls
- Filtering/sorting/transforming tool results before Claude sees them
- Tasks where intermediate data shouldn't influence Claude's reasoning
- Parallel operations across many items (checking 50 endpoints)

**Less beneficial**:
- Simple single-tool invocations
- Tasks where Claude should see all intermediate results
- Quick lookups with small responses

### 3. Tool Use Examples

**Problem**: JSON Schema defines structure but can't express usage patterns
- Format ambiguity (date formats, ID conventions)
- Nested structure usage (when to populate fields)
- Parameter correlations (how fields relate)

**Solution**: Provide sample tool calls directly in tool definitions via `input_examples` field
- Shows concrete usage patterns instead of relying on schema alone
- Claude learns format conventions, nested structure patterns, optional parameter correlations

**Results**: Improved accuracy from 72% → 90% on complex parameter handling

**When to use**:
- Complex nested structures where valid JSON doesn't imply correct usage
- Tools with many optional parameters where inclusion patterns matter
- APIs with domain-specific conventions not captured in schemas
- Similar tools where examples clarify which one to use

**Less beneficial**:
- Simple single-parameter tools with obvious usage
- Standard formats like URLs/emails Claude already understands
- Validation concerns better handled by JSON Schema constraints

## Real-World Application

**Claude for Excel**: Uses Programmatic Tool Calling to read and modify spreadsheets with thousands of rows without overloading model's context window

## Architecture: How Features Work Together

These three features are **complementary**, solving different bottlenecks:
- Tool Search Tool: Ensures right tools are found (addresses context bloat)
- Programmatic Tool Calling: Ensures efficient execution (addresses intermediate result pollution)
- Tool Use Examples: Ensures correct invocation (addresses parameter errors)

**Beta header required**:
```python
client.beta.messages.create(
    betas=["advanced-tool-use-2025-11-20"],
    model="claude-sonnet-4-5-20250929",
    max_tokens=4096,
    tools=[
        {"type": "tool_search_tool_regex_20251119", "name": "tool_search_tool_regex"},
        {"type": "code_execution_20250825", "name": "code_execution"},
        # Your tools with defer_loading, allowed_callers, and input_examples
    ]
)
```

## Key Insight for Slide 18

The article explicitly states the inference pass reduction mechanism:

> "When Claude orchestrates 20+ tool calls in a single code block, you eliminate 19+ inference passes. The API handles tool execution without returning to the model between each call."

This is DIFFERENT from Skills but COMPLEMENTARY:
- **Skills** solve the "which capabilities to load" problem (progressive context loading)
- **Programmatic Tool Calling** solves the "how to execute tools efficiently" problem (reduce inference passes)
- Skills can invoke MCP tools programmatically, combining both optimizations

## Acknowledgements

Written by Bin Wu, with contributions from the Claude Developer Platform team. Drew inspiration from Joel Pobar's LLMVM, Cloudflare's Code Mode, and Code Execution as MCP.
