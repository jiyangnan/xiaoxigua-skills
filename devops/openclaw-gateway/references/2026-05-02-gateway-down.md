# OpenClaw Gateway — Session Reference

## 2026-05-02: Gateway not loaded + Kimi quota exhaustion

### Symptoms
- OpenClaw GUI could not enter conversation page
- Gateway LaunchAgent plist existed but was "not loaded" by launchd

### Root Cause Chain
1. LaunchAgent was installed but launchd had no loaded job
2. After restarting, gateway came up but `kimi/kimi-code` returned 403
3. Kimi Coding Plan billing cycle quota exhausted
4. GUI appeared broken because primary model was unreachable

### Fix Applied
1. `openclaw gateway restart` — re-bootstrapped launchd service
2. Edited `~/.openclaw/openclaw.json`:
   - Changed `agents.defaults.model.primary` from `kimi/kimi-code` to `zai/glm-5.1`
   - Moved `kimi/kimi-code` to fallbacks list
3. `openclaw gateway stop` then `openclaw gateway restart`
4. Gateway ready confirmed after ~30s warm-up (PID 9043)

### Error Log Excerpts
```
handshake timeout conn=ced0d6ee... peer=127.0.0.1:54080->127.0.0.1:18789
403 {"error":{"type":"permission_error","message":"You've reached your usage limit for this billing cycle."}}
provider: kimi, model: kimi-code, httpCode: 403
```

### Non-Fatal Warnings Observed
- `Skipping escaped skill path outside its configured root` — tavily-* symlinks point to `~/.agents/skills/` which is outside `~/.openclaw/skills/`. Harmless.
- `[BAD_ALIAS] YAMLWarning: Alias ending in : is ambiguous` — SKILL.md files with `scripts/:` in markdown. Non-fatal.
- `[MODULE_TYPELESS_PACKAGE_JSON]` — workspace hooks handler.ts needs `"type": "module"` in package.json. Performance warning only.
