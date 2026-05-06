---
name: hermes-plugin-dev
version: 1.0.0
description: |
  Create, register, and debug Hermes Agent plugins. Covers the plugin hook system,
  directory structure, context injection via pre_llm_call, session DB access,
  and common pitfalls. Use when building or debugging a Hermes plugin.
trigger: |
  Use when: (1) creating a new Hermes plugin, (2) debugging a plugin that
  doesn't fire or doesn't inject context, (3) configuring plugins.enabled
  in config.yaml, (4) implementing auto-indexing, anti-amnesia, or any
  code-level behavior that should happen on session events.
---

# Hermes Plugin Development

## Overview

Hermes plugins are Python packages under `~/.hermes/plugins/<name>/` that
register **hooks** (event callbacks) and optionally **tools** and **commands**.
Hooks fire at specific points in the agent lifecycle — they run unconditionally
via code, NOT via LLM compliance like skills.

**When to use a plugin vs a skill:**
- **Plugin**: Needs code-level enforcement (auto-indexing, pre/post hooks, context injection)
- **Skill**: LLM-guided workflow (step-by-step instructions, checklists)

## Directory Structure

```
~/.hermes/plugins/<plugin-name>/
├── plugin.yaml      # Manifest (required)
└── __init__.py      # Registration (required)
```

### plugin.yaml

```yaml
name: my-plugin
version: 1.0.0
description: "What this plugin does"
hooks:
  - on_session_finalize
  - pre_llm_call
# Optional: provides_tools, provides_commands
```

### __init__.py

```python
def register(ctx) -> None:
    ctx.register_hook("hook_name", callback_function)
    # Optional:
    # ctx.register_tool(name, toolset, schema, handler, ...)
    # ctx.register_command(name, handler, description, ...)
```

## Enabling a Plugin

Add to `~/.hermes/config.yaml`:

```yaml
plugins:
  enabled:
    - my-plugin
    - disk-cleanup  # bundled plugin
```

**Gateway restart required** after changing plugin code or config.

## Available Hooks

Defined in `hermes_agent/hermes_cli/plugins.py` → `VALID_HOOKS`:

| Hook | When it fires | Use case |
|------|---------------|----------|
| `pre_tool_call` | Before each tool invocation | Intercept/modify tool args |
| `post_tool_call` | After each tool invocation | Track tool usage, auto-cleanup |
| `pre_llm_call` | Before each LLM API call | **Inject context into user message** |
| `post_llm_call` | After each LLM API call | Log/audit responses |
| `pre_api_request` | Before HTTP request to provider | Add headers, modify payload |
| `post_api_request` | After HTTP response | Log latency, retry on errors |
| `on_session_start` | New session begins (gateway) | Initialize session-scoped state |
| `on_session_end` | Session ends | Cleanup, summarize |
| `on_session_finalize` | Session finalized | **Auto-index session transcript** |
| `on_session_reset` | Session reset | Migrate state to new session |
| `subagent_stop` | Subagent completes | Aggregate subagent results |
| `pre_gateway_dispatch` | Before message dispatch | Skip/rewrite messages |

### Critical: Which Hooks Actually Fire in Gateway

**Confirmed working** (source: `gateway/run.py`):
- `on_session_finalize` — fires at `run.py:5075` when session ends
- `on_session_reset` — fires at `run.py:5111` on session reset
- `pre_gateway_dispatch` — fires at `run.py:1774` before message processing
- `pre_tool_call` / `post_tool_call` — fires in `model_tools.py`

**Confirmed working** (source: `cli.py`):
- `on_session_finalize` — fires at `cli.py:749` on CLI exit

**Beware**: `on_session_start` and `on_session_end` are in VALID_HOOKS but may not be emitted by all code paths. Prefer `on_session_finalize` for post-session work and `pre_llm_call` for pre-session context injection.

## Context Injection Pattern (Anti-Amnesia)

The `pre_llm_call` hook can return `{"context": "..."}` which gets injected into
the **user message** (not system prompt). This preserves prompt cache prefix.

**Key**: Inject only ONCE per session to avoid repeating context on every turn.

```python
import threading
from typing import Any, Dict, Optional

_injected: Dict[str, bool] = {}
_lock = threading.Lock()

def _on_pre_llm_call(session_id: str = "", **_: Any) -> Optional[Dict[str, str]]:
    if not session_id:
        return None

    with _lock:
        if _injected.get(session_id):
            return None
        _injected[session_id] = True

    try:
        content = Path("~/.hermes/context-brief.md").expanduser().read_text().strip()
        if content:
            return {"context": content}
    except Exception:
        pass
    return None

def register(ctx):
    ctx.register_hook("pre_llm_call", _on_pre_llm_call)
```

**Why user message, not system prompt**: System prompt is cached. Injecting into user
message preserves the cache hit, saving tokens on every turn after the first.

## Session DB Access from Plugins

The Hermes session transcript is in SQLite:

```
~/.hermes/hermes-agent/sessions.db
```

**Schema (key tables)**:

```sql
-- sessions table
SELECT id, tool_call_count, message_count, created_at, updated_at
FROM sessions WHERE id = ?;

-- messages table
SELECT role, content FROM messages
WHERE session_id = ? AND role = 'assistant'
ORDER BY id DESC LIMIT 3;
```

**Example: check if session was non-trivial**:

```python
import sqlite3
from pathlib import Path

SESSION_DB = Path.home() / ".hermes" / "hermes-agent" / "sessions.db"

def _get_session_stats(session_id: str) -> dict:
    conn = sqlite3.connect(str(SESSION_DB), timeout=5)
    conn.row_factory = sqlite3.Row
    row = conn.execute(
        "SELECT tool_call_count, message_count FROM sessions WHERE id = ?",
        (session_id,),
    ).fetchone()
    conn.close()
    if row:
        return {"tool_call_count": row["tool_call_count"] or 0,
                "message_count": row["message_count"] or 0}
    return {"tool_call_count": 0, "message_count": 0}
```

## Plugin Discovery Paths

Plugins are loaded from (later sources override earlier):

1. **Bundled**: `<repo>/plugins/<name>/` (shipped with hermes-agent)
2. **User**: `~/.hermes/plugins/<name>/`
3. **Project**: `./.hermes/plugins/<name>/` (opt-in via `HERMES_ENABLE_PROJECT_PLUGINS`)
4. **Pip**: packages with `hermes_agent.plugins` entry-point group

**Memory plugins** (`exclusive` kind) use a separate discovery path and provider selection via config.

## PluginContext API

The `ctx` object passed to `register(ctx)` provides:

| Method | Description |
|--------|-------------|
| `ctx.register_hook(name, callback)` | Register a hook callback |
| `ctx.register_tool(name, toolset, schema, handler, ...)` | Register a tool |
| `ctx.register_command(name, handler, description, args_hint)` | Register a slash command |
| `ctx.register_cli_command(name, help, setup_fn, handler_fn)` | Register a CLI subcommand |
| `ctx.register_context_engine(engine)` | Register a context engine |
| `ctx.dispatch_tool(tool_name, args, **kwargs)` | Call a tool from plugin code |
| `ctx.inject_message(content, role)` | Inject message into active conversation |

## Pitfalls

1. **Gateway restart required** — Plugin code changes don't hot-reload. Always restart.
2. **`plugins.enabled` must list your plugin** — Plugins are opt-in by default.
3. **Hook callbacks must accept `**kwargs`** — Not all kwargs are passed in all code paths.
4. **Thread safety** — Gateway handles concurrent messages. Use locks for shared state.
5. **Never crash the agent** — Wrap all hook logic in try/except. A crashing plugin takes down the agent.
6. **`on_session_start` may not fire** — Prefer `pre_llm_call` with first-call detection for session-start behavior.
7. **Session DB path varies** — Use `HERMES_HOME` env var or `hermes_constants.get_hermes_home()`, don't hardcode `~/.hermes`.
8. **Config.yaml `hooks: {}`** — This is the hook approval config, NOT plugin hooks. Plugin hooks are registered via `ctx.register_hook()` in code.

## Reference: disk-cleanup Plugin

The bundled `disk-cleanup` plugin is the canonical example:

```python
# plugins/disk-cleanup/__init__.py
def register(ctx) -> None:
    ctx.register_hook("post_tool_call", _on_post_tool_call)
    ctx.register_hook("on_session_end", _on_session_end)
    ctx.register_command("disk-cleanup", handler=_handle_slash, ...)
```

Source: `~/.hermes/hermes-agent/plugins/disk-cleanup/`
