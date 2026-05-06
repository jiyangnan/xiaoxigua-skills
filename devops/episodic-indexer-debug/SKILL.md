---
name: episodic-indexer-debug
description: Debug and fix reference for the Episodic Indexer Hermes plugin — hook lifecycle, known issues, backfill mechanism, verification commands.
---

# Episodic Indexer Debug & Fix Reference

## Architecture
- **Plugin path:** `~/.hermes/plugins/episodic-indexer/__init__.py`
- **State DB:** `~/.hermes/state.db` (not sessions.db)
- **Context brief:** `~/.hermes/episodic-index/context-brief.md`
- **Embedding:** Gemini embedding-001 (free, 5 req/s)
- **⚠️ GLM (z.ai) embed API: 余额不足，不可用**

## Hook Lifecycle
1. `on_register` — plugin init, register hooks
2. `pre_llm_call` — inject context-brief into system prompt (sync) + trigger backfill (async thread)
3. `on_session_finalize` — index current session when it closes

## Known Issue: `on_session_finalize` rarely fires
- **Root cause:** `idle_minutes: 1440` (24h) in Gateway config
- Sessions never expire given normal usage frequency, so the finalize hook never triggers
- **Fix:** Backfill mechanism in `pre_llm_call` compensates

## Backfill Mechanism
- On each new session's first LLM call, spawns async thread
- Scans `state.db` for last 3 non-trivial sessions (tool_calls > 3)
- Checks `episodes.source` column for deduplication
- Indexes any missing sessions via `ei add`
- Updates `context-brief.md` after indexing

## Key Code Points
- `_ei_add(session_id, title, summary, tags, source=session_id)` — source param for dedup
- `_is_session_indexed(session_id)` — checks `episodes.source`
- `_backfill_unindexed_sessions(limit=3)` — async safe, called from `pre_llm_call`
- `INSERT OR REPLACE` in episodes table ensures idempotency

## Verification Commands
```bash
# Check episode count
cd ~/.hermes && sqlite3 state.db "SELECT COUNT(*) FROM episodes;"

# Check if a session is indexed
sqlite3 state.db "SELECT id FROM episodes WHERE source LIKE '%SESSION_ID%';"

# View recent sessions in state.db
sqlite3 state.db "SELECT session_id, tool_call_count, message_count, started_at FROM sessions ORDER BY started_at DESC LIMIT 10;"

# Test Gemini embedding
curl -s "https://generativelanguage.googleapis.com/v1beta/models/text-embedding-004:embedContent?key=$GEMINI_API_KEY" -H 'Content-Type: application/json' -d '{"model":"models/text-embedding-004","content":{"parts":[{"text":"test"}]}}' | python3 -c "import sys,json;d=json.load(sys.stdin);print(len(d['embedding']['values']),'dims')"
```
