# agent-from-scratch

A minimal tool-using agent built directly on `anthropic.messages.create` — no frameworks, no Pydantic, under 100 lines of agent code. Three tools (`web_search` via Tavily, `read_file`, `write_file`), explicit `stop_reason` handling, parallel tool dispatch, and errors-as-data.

## Prerequisites

- Python 3.12
- [`uv`](https://docs.astral.sh/uv/) for env and dependency management
- An Anthropic API key (`ANTHROPIC_API_KEY`)
- A Tavily API key (`TAVILY_API_KEY`)

## Installation

```bash
git clone <repo-url> && cd agent-from-scratch
uv venv
uv sync
cp .env.example .env   # then fill in your keys
```

`.env` must contain:

```env
ANTHROPIC_API_KEY=sk-ant-...
TAVILY_API_KEY=tvly-...
MODEL=claude-haiku-4-5
```

Optional overrides: `MAX_TURNS` (default `10`), `MAX_RESULT_CHARS` (default `500`).

## Usage

Run the default task:

```bash
uv run python agent.py
```

Override the task with a CLI arg:

```bash
uv run python agent.py "Find the current Python version and write it to version.txt"
```

Run the test suite:

```bash
uv run pytest
```

## Project layout

| File       | Role                                                              |
|------------|-------------------------------------------------------------------|
| `agent.py` | Loop: env load, client init, `stop_reason` branches, trace print. |
| `tools.py` | Three tool functions, `TOOLS` schema list, `dispatch` wrapper.    |
| `tests/`   | Unit tests for tools and dispatch (no live API calls).            |

## Tools

| Name         | Signature                          | Notes                                  |
|--------------|------------------------------------|----------------------------------------|
| `web_search` | `(query: str) -> str`              | Tavily-backed; module-level client.    |
| `read_file`  | `(path: str) -> str`               | UTF-8 text; binary returns `Error: …`. |
| `write_file` | `(path: str, content: str) -> str` | Overwrites; missing dir returns error. |

## stop_reason values

Every `client.messages.create(...)` response carries a `stop_reason` that tells the loop why the model stopped. The agent handles all four values explicitly:

| Value           | Meaning                                                                 | Loop action                                        |
|-----------------|-------------------------------------------------------------------------|----------------------------------------------------|
| `end_turn`      | Model is done answering — no further turn expected.                     | Print `=== DONE ===` and break.                    |
| `tool_use`      | Model emitted one or more `tool_use` blocks and is waiting for results. | Dispatch all tool calls, append results.           |
| `max_tokens`    | Model hit the per-call `max_tokens` cap before finishing its response.  | Print `=== HALT: max_tokens ===` and break.        |
| `stop_sequence` | Model produced a configured stop sequence (none configured here).       | Falls into the unhandled branch and breaks safely. |

Mapped one-for-one to the loop in `agent.py`:

```python
if response.stop_reason == "end_turn":
    print("=== DONE ===")
    break
elif response.stop_reason == "max_tokens":
    print("=== HALT: max_tokens ===")
    break
elif response.stop_reason == "tool_use":
    ...  # parallel dispatch, see below
else:
    print(f"=== HALT: unhandled stop_reason {response.stop_reason} ===")
    break
```

## Parallel tool calls

When `stop_reason == "tool_use"`, the assistant message can carry **several** `tool_use` blocks in a single turn — for example, two `web_search` calls plus one `read_file`. The agent treats this as the contract:

1. Append the **whole** assistant message (`response.content`) to the conversation. All `tool_use` blocks must travel together.
2. Run every tool via `dispatch(...)` and collect one `tool_result` per `tool_use_id`.
3. Append a **single** user message whose `content` is the list of all `tool_result` blocks, in the same order.

In code this is one list comprehension:

```python
results = [dispatch(b.name, b.input, b.id) for b in tool_uses]
messages.append({"role": "user", "content": results})
```

Two rules the API enforces:

- Every `tool_use_id` from the assistant turn must have a matching `tool_result` in the next user turn — partial replies raise a 400.
- `tool_result` blocks belong in **one** user message, not several. Splitting them breaks the turn pairing.

The dispatch step itself is sequential here (simple, deterministic logging); for I/O-heavy tools it could be parallelised with threads without changing the message contract.

## Tool error handling

Tool failures are returned to the model as data, never raised. The policy has three rules:

1. **Per-tool catch.** Each tool function returns a string. Exceptions and bad inputs become a string starting with `Error:` (e.g. `Error: file not found – out.md`). The tool itself never crashes the loop.
2. **`is_error: true` on the tool_result.** `dispatch(...)` wraps the string in a `tool_result` block and sets `is_error=True` whenever the content starts with `Error:` or an exception was caught. The model receives the failure inline and can decide how to proceed.
3. **Model decides retry.** No automatic retries in code. The agent appends the `tool_result` and lets the model choose: rephrase the call, try a different tool, or stop. This keeps the control loop trivial and pushes recovery logic to the part of the system best equipped for it.

Unknown tool names are handled the same way: `dispatch` returns `Error: unknown tool – <name>` with `is_error=True` instead of raising.
