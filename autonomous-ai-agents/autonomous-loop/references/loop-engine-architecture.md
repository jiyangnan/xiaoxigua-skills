# loop_engine.py — Implementation Reference

## Location

```
~/agent-cognitive-kit/scripts/loop_engine.py
```

Wrapper script (CLI entry point):
```
~/agent-cognitive-kit/scripts/loop → ~/.local/bin/loop
```

## Design Decisions

| Decision | Why |
|----------|-----|
| Pure Python stdlib (json, uuid, fcntl, argparse) | Zero external deps. Must work on any machine without pip install. |
| JSON state file (not SQLite) | Loop state is small (< 1KB typical), read/write once per iteration. JSON + fcntl is simpler and sufficient. Episodic Index uses SQLite because it needs vector search — loops don't. |
| fcntl file locking | Prevents concurrent writes if two processes accidentally access same state.json. Atomic write via tmp+rename. |
| Archive on end (not delete) | Completed loops are moved to `history/` with timestamp+ID filename. Useful for post-mortem and pattern analysis. |
| Symlink to ~/.local/bin (not /usr/local/bin) | No sudo needed. ~/.local/bin already in PATH via .zshrc. |

## State Schema

```json
{
  "loop_id": "8-char uuid prefix",
  "goal": "string",
  "target": "verifiable condition",
  "constraints": ["list"],
  "budget": { "max_iterations": 20 },
  "status": "RUNNING|DONE|STUCK|STOPPED|ABORTED|PIVOTING",
  "current_iteration": 0,
  "history": [
    {
      "iteration": 1,
      "action": "what was done",
      "hypothesis": "expected outcome",
      "observation": "actual outcome",
      "evaluation": null,
      "timestamp": "ISO8601"
    }
  ],
  "pivot_count": 0,
  "last_progress_iteration": 0,
  "started_at": "ISO8601",
  "updated_at": "ISO8601"
}
```

## Anti-Pattern Detection Algorithms

### Blind Retry
- **Check**: `history[-1].action == history[-2].action`
- **Threshold**: 2 consecutive identical actions
- **Result**: Auto-STUCK (immediate, no eval needed)

### Phantom Progress
- **Check**: Last 3 observations are "highly similar"
- **Algorithm**: Character set overlap ratio > 0.8 AND one is substring of another
- **Minimum observation length**: 10 chars (skip trivial observations)
- **Result**: Warning + PIVOT suggestion (not auto-STUCK, allows one more attempt)

### Pivot Exhaustion
- **Check**: `pivot_count >= 2`
- **Result**: Auto-STUCK

## Termination Priority

The eval function checks in this order:
1. Budget exhausted → STOPPED
2. Blind retry → STUCK
3. Pivot exhaustion → STUCK
4. Same observation as previous → PIVOTING
5. Otherwise → RUNNING (progress detected or first iteration)

## Relationship to Other Cognitive Modules

```
First-Principles → Why we chose this design (not convention)
Episodic Index   → Loop history could be indexed as episodes for cross-session learning
Heartbeat Pattern → A heartbeat cycle can USE autonomous-loop internally
Autonomous Loop  → This module — the state machine for iterative execution
```

## Known Limitations

- **No concurrent loop support**: Only one active loop at a time (single state.json). Multi-agent parallel loops would need per-agent state files.
- **Observation similarity is heuristic**: Character set overlap is crude. For short observations (< 20 chars), phantom progress detection may false-positive or false-negative.
- **No auto-resume**: `loop end` archives and removes state.json. Manual restart requires `loop start` again. Could add `loop resume` in future reading from archive.
