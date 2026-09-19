# LangChain — `langchain-algenta`

Governed-execution-aware [`BaseTool`](https://python.langchain.com/api_reference/core/tools/langchain_core.tools.base.BaseTool.html)
list for LangChain / LangGraph, built on `langchain-mcp-adapters` with a real
`ToolCallInterceptor` — typed receipts, and a catchable `AlgentaExecutionBlocked` denial that is
deliberately *not* a `ToolException` (so it propagates to your code instead of being swallowed
into a chat message).

[![PyPI](https://img.shields.io/pypi/v/langchain-algenta.svg)](https://pypi.org/project/langchain-algenta/)

## Install

```bash
pip install langchain-algenta            # tools only (langchain-core + langchain-mcp-adapters)
pip install "langchain-algenta[quickstart]"  # + full langchain, for create_agent below
```

`langgraph` is **not** a runtime dependency — the tools are plain `BaseTool`s that work inside a
`langgraph` agent if that's how you build yours.

## Quickstart

```python
from langchain.agents import create_agent
from langchain_algenta import AlgentaExecutionBlocked, create_algenta_tools

tools = await create_algenta_tools(base_url="http://localhost:8000/mcp", profile="execute")
agent = create_agent("openai:gpt-5", tools=tools)
try:
    result = await agent.ainvoke(
        {"messages": [{"role": "user", "content": "Execute the decision we just logged."}]}
    )
except AlgentaExecutionBlocked as blocked:
    # blocked.gate is one of "idempotency" | "confidence" | "risk_floor"
    print(f"blocked by the {blocked.gate!r} gate: {blocked.denial.message}")
```

`profile="observe"` is the default. Endpoint resolves from `base_url=` → `ALGENTA_BASE_URL` →
`http://localhost:8000/mcp` — always your own engine (see [[Self-Hosted]]).

## Profiles

All four, per the [[contract|Tool-Contract]]: `observe` (default) · `govern` · `execute` · `full`
(opt-in). `force`/`override_safety` are stripped from every advertised schema **and** scrubbed
from forwarded arguments; the interceptor also refuses out-of-profile calls as defense-in-depth.

## Notes

- **Receipts**: `parse_receipt(payload)` parses a successful `execute_decision` payload into an
  `ExecutionReceipt`. The tool's return value itself stays the raw `CallToolResult` — the
  interceptor type doesn't allow arbitrary Python objects, an honest shape difference from the
  pydantic-ai / AI SDK siblings, not an oversight.
- **Denials are synchronous**: success or one of three named gates in the same call — no
  "pending approval" state. Unrecognized errors pass through `langchain-mcp-adapters`' own
  handling, unwrapped.
- **Tests**: 55-test suite against a real `FastMCP` stub server on a real socket —
  `uv run --package langchain-algenta pytest langchain-algenta/tests -v` from `python/`.

**Full reference:** [package README](https://github.com/thyn-ai/algenta-integrations/tree/main/python/langchain-algenta)
(denial mapping, `ToolCallInterceptor` design, why no `langgraph` dependency).
