---
name: episodic-index
version: 3.2
description: |
  Hybrid Vector-Graph episodic memory with Hermes plugin integration.
  Auto-indexes non-trivial sessions via on_session_finalize hook + backfill
  safety net in pre_llm_call, injects recent context on first LLM call
  to prevent amnesia. Dual retrieval: vector (semantic similarity) + graph (relational proximity).
trigger: |
  Use when: (1) the user asks "what did we do about X?" or "have we encountered Y before?",
  (2) you need cross-session context about past work,
  (3) indexing a completed task as an episode for future recall,
  (4) managing or debugging the episodic-indexer plugin.
  **IMPORTANT**: Prefer `ei search` over `session_search` for "what did we do before" queries.
---

# Episodic Index — Hybrid Vector-Graph + Plugin Integration

## Architecture

| Design Decision | Why (root reason) |
|----------------|-------------------|
| Dual index (vector + graph) | Their failure modes are orthogonal: vector misses structural relations, graph misses fuzzy semantics. Combining = coverage neither has alone. |
| Plugin hooks for auto-indexing | Declarative skills rely on LLM compliance — unreliable. Code-level hooks fire unconditionally. |
| context-brief.md for session continuity | Session reset (idle 1440min / daily 4am) wipes all context. A dynamic brief file survives resets. |
| Google Gemini embedding (default) | GLM embedding-3 and OpenAI text-embedding-3-small both had balance/quota issues. Google gemini-embedding-001 is free tier. |

## File Layout

```
~/.hermes/
├── episodic-index/
│   ├── db/
│   │   ├── episodes.db        # Episode records + embeddings (SQLite)
│   │   └── graph.json         # Entity co-occurrence graph
│   ├── indexer.log            # Independent plugin log (not subject to gateway rotation)
│   └── scripts/
│       ├── episodic_index.py  # CLI engine
│       ├── ei                 # Wrapper (sets env vars)
│       └── backfill-cron.py   # Cron safety net (every 6h, scans past 24h)
├── context-brief.md           # Dynamic context for anti-amnesia (auto-updated by plugin)
└── plugins/
    └── episodic-indexer/      # Hermes plugin for auto-indexing
        ├── plugin.yaml
        └── __init__.py
```

## Plugin Hooks

The `episodic-indexer` plugin registers two hooks:

### `on_session_finalize` — Auto-index non-trivial sessions
1. Query session DB for `tool_call_count` and `message_count`
2. If `tool_calls ≤ 3 AND turns ≤ 5` → skip (trivial session)
3. Extract last 3 assistant messages as summary
4. Call `ei add` to write to episodic index
5. Regenerate `~/.hermes/context-brief.md`

### `pre_llm_call` — Inject context on first LLM call + backfill missed sessions
1. Track injected sessions in memory (thread-safe)
2. On first call of a new session → read `context-brief.md`
3. Return `{"context": "..."}` for injection into user message
4. Subsequent calls in same session → skip (already injected)
5. **Spawn daemon thread** running `_backfill_unindexed_sessions(current_session_id, limit=5)`
   - Scans state.db for recent non-trivial sessions not yet in episodic DB
   - Deduplicates via `episodes.source` column (same column used by `on_session_finalize`)
   - If any new episodes indexed → regenerates `context-brief.md`
   - Non-blocking: never delays the LLM response

### `context-brief.md` Quality (updated 2026-05-02)

The brief is generated with dedup, priority sorting, and caps to maximize signal-to-noise:

1. **Dedup**: Episodes with identical `topic` field are merged (keep most recent)
2. **Priority sort**: Interactive sessions (discord/telegram/weixin) rank above cron sessions
3. **Caps**: `in_progress ≤ 5`, `completed ≤ 3`
4. Fetches `CONTEXT_BRIEF_MAX_EPISODES * 2` raw episodes before dedup to ensure enough remain after merging

### Cron Safety Net (added 2026-05-02)

`backfill-cron.py` runs every 6 hours via Hermes cron (`episodic-backfill-safety-net`), scanning the past 24h for any sessions the real-time backfill missed. Reports to Discord.

```bash
# Manual run
python3 ~/.hermes/episodic-index/scripts/backfill-cron.py --limit 20 --hours 24
```

## CLI Commands

```bash
# Add an episode
ei add "SUMMARY" --entities "Entity1" "Entity2" --tags "tag1" "tag2" --source "session:YYYY-MM-DD"

# Search episodes (hybrid: vector + graph)
ei search "QUERY" --top-k 5 --vector-weight 0.7 --graph-weight 0.3

# Get recent episodes (no embedding API call needed)
ei recent --count 10

# Statistics
ei stats

# Reset all data (destructive)
ei reset
```

## Workflow: Episode Retrieval

When the user references past work or you need cross-session context:

1. **Query**: Run `ei search "QUERY"` with a natural language query
2. **Interpret**: Check `vector_score` vs `graph_score` — high vector = semantic match, high graph = relational match
3. **Cross-reference**: If results reference entities, consider a second search centered on those entities
4. **Prefer `ei search` over `session_search`** for "what did we do before" queries

## Configuration

| Env Var | Default | Description |
|---------|---------|-------------|
| `COGNITIVE_KIT_HOME` | `~/.hermes/episodic-index` | Base data directory |
| `COGNITIVE_KIT_EMBED_PROVIDER` | `google` | Provider: `google` / `openai` / `glm` |
| `COGNITIVE_KIT_EMBED_MODEL` | `gemini-embedding-001` | Model name |
| `COGNITIVE_KIT_EMBED_DIM` | `3072` | Embedding dimensions |

## `on_session_finalize` Trigger Mechanism (CRITICAL)

This hook **only fires at session boundaries**, NOT when a session naturally "ends":

| Trigger Path | When it fires | Notes |
|---|---|---|
| `/new` command | User explicitly resets session | Most reliable in CLI |
| `GatewayRunner.stop()` | Gateway process shuts down | Covers graceful shutdown |
| `_session_expiry_watcher()` | Session idle exceeds `idle_minutes` in config.yaml | **Default: 1440 min = 24h** |

**🔴 The 24h idle default means Discord sessions will NEVER auto-index.** The watcher runs every 300s (5 min) but checks if the session has been idle for `idle_minutes`. Since usage frequency > 24h interval, sessions never expire, so `on_session_finalize` never fires.

**Diagnosing hook failures:**
```bash
# 1. Check independent plugin log (RELIABLE — not subject to gateway log rotation)
tail -20 ~/.hermes/episodic-index/indexer.log

# 2. Check if the hook registered at all (may be empty if log rotated)
grep "episodic-indexer plugin registered" ~/.hermes/logs/gateway.log | tail -3

# 3. Check if on_session_finalize actually fired
grep "on_session_finalize" ~/.hermes/episodic-index/indexer.log

# 4. Check if pre_llm_call injected context
grep "pre_llm_call: injecting" ~/.hermes/episodic-index/indexer.log

# 5. Check the idle expiry config
grep -A3 "session_reset" ~/.hermes/config.yaml
```

**Fix (implemented 2026-04-30): Backfill mechanism in `pre_llm_call`.**
Rather than changing the global `idle_minutes`, the plugin now retroactively indexes missed sessions on every new session's first LLM call:
1. `_on_pre_llm_call` fires → injects context-brief (sync) → spawns daemon thread for backfill (async, non-blocking)
2. `_backfill_unindexed_sessions()` scans state.db for recent sessions with `tool_call_count > 3`
3. Skips any already in episodes DB (matched by `source` column) — dedup safe
4. Processes up to `limit=5` per trigger to avoid burst on startup
5. If any indexed → regenerates `context-brief.md`

This means `on_session_finalize` is now a **nice-to-have fast path** (fires on explicit `/new` or gateway shutdown), while backfill is the **reliable safety net** that catches everything else.

## Embedding Provider Status

| Provider | Status | Notes |
|---|---|---|
| **Google Gemini** (gemini-embedding-001) | ✅ Free, working | Free tier via Google AI Studio. 3072-dim. ~1s/call. No billing required. |
| GLM / zhipu (embedding-3) | ❌ Balance insufficient | 429 error: "Insufficient balance or no resource package." Had issues before. |
| OpenAI (text-embedding-3-small) | ⚠️ Paid | Works but costs money. Only use if Gemini fails. |

**To verify Gemini is working:**
```bash
python3 -c "
import httpx, os
key = open(os.path.expanduser('~/.hermes/.env')).read()
key = [l.split('=',1)[1] for l in key.splitlines() if l.startswith('GOOGLE_API_KEY=')][0]
r = httpx.post('https://generativelanguage.googleapis.com/v1beta/models/gemini-embedding-001:embedContent',
    params={'key': key},
    json={'model': 'models/gemini-embedding-001', 'content': {'parts': [{'text': 'test'}]}},
    timeout=15)
print('OK' if r.status_code == 200 else f'FAIL: {r.status_code}')
"
```

## Pitfalls

- **🔴 CLI vs Plugin path mismatch (FIXED 2026-04-30)**: The CLI (`episodic_index.py`) originally defaulted `COGNITIVE_KIT_HOME` to `~/.agent-cognitive-kit/data/episodic-index/` while the Plugin (`__init__.py`) used `~/.hermes/episodic-index/`. This caused `ei search`, `ei recent`, `ei stats` to always return empty — the CLI was reading a separate empty database. Fixed by aligning CLI default to `~/.hermes/episodic-index/`. If you see `ei` commands returning `[]` despite data existing, check that `COGNITIVE_KIT_HOME` or the hardcoded default matches where the plugin writes.
- **🔴 `on_session_finalize` not firing (FIXED 2026-04-30)**: Root cause was `idle_minutes: 1440` in config.yaml (24h expiry). Discord sessions never expire because usage frequency > 24h interval. **Fix**: Added backfill mechanism in `pre_llm_call` that runs in a daemon thread, scanning state.db for unindexed non-trivial sessions (limit=3 per trigger). Dedup via `episodes.source` column. `on_session_finalize` is now a fast path for explicit `/new` resets; backfill is the reliable safety net.
- **Embedding API latency**: Each add/search requires an API call (~2-4s for Google). Batch adds if possible.
- **Graph scores are 0 with few episodes**: Graph signal needs ≥ 5-10 episodes sharing entities to produce non-zero scores.
- **Entity naming must be consistent**: "Hermes Agent" ≠ "hermes-agent" in the graph. Use canonical names.
- **No incremental embedding updates**: Changing a summary requires deleting and re-adding.
- **Plugin requires gateway restart**: After changing plugin code or config.yaml `plugins.enabled`, restart the gateway.
- **context-brief.md staleness**: If `on_session_finalize` doesn't fire (gateway crash, session timeout edge case), context-brief won't update. Check `stat -f "%Sm" ~/.hermes/context-brief.md` if context injection seems stale.
- **🔴 Gateway logs unreliable for plugin debugging (FIXED 2026-05-02)**: `gateway.log` is subject to rotation/clearing, causing `grep` for hook events to return 0 hits even when the plugin is working. **Fix**: Plugin now writes to its own independent log at `~/.hermes/episodic-index/indexer.log`. Always check this file first.
- **🔴 Logger init before HERMES_HOME (FIXED 2026-05-02)**: If you add a FileHandler to the logger at module top-level, `HERMES_HOME` must be defined FIRST. Python executes module-level code top-to-bottom. A `FileHandler` referencing `HERMES_HOME` before it's defined raises `NameError`. Place logger setup code after all path constants.
- **🔴 state.db `started_at` is Unix timestamp float, not ISO string**: When querying sessions by time range, use `.timestamp()` (float) not `.isoformat()` (string). The column stores values like `1777719278.4958432`.
- **🔴 Importing plugin module from external scripts**: `sys.path.insert` + `from __init__ import X` does NOT work reliably (Python treats `__init__.py` specially). Use `importlib.util.spec_from_file_location()` instead — see `backfill-cron.py` for the correct pattern.
- **🔴 `hermes restart` does not exist**: The correct command is `hermes gateway restart`.
- **context-brief noise from cron sessions**: Without dedup, repeated cron runs (e.g., BotLearn heartbeat every few hours) flood the brief with identical topics. The current dedup logic merges by `topic` field — this works for structured JSON summaries but not for old-format text summaries where topic extraction falls back to first-line heuristics.
