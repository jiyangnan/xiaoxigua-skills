---
name: openclaw-gateway
description: Troubleshoot and maintain the OpenClaw Gateway service. Use when the GUI can't connect, agent won't respond, or gateway needs restart/config changes.
version: 1.0.0
metadata:
  hermes:
    tags: [openclaw, gateway, troubleshooting, daemon, provider, config]
---

# OpenClaw Gateway Troubleshooting

## Architecture

OpenClaw has two separate CLIs on this system:
- **`opencli`** (v1.7.8 at `~/.npm-global/bin/opencli`) — browser automation, `boss search`, `doctor`, etc.
- **`openclaw`** (`~/.npm-global/bin/openclaw`) — agent gateway, model config, provider management

They share some config but are independent processes.

## Key Paths

| Item | Path |
|------|------|
| Gateway config | `~/.openclaw/openclaw.json` |
| LaunchAgent plist | `~/Library/LaunchAgents/<LAUNCH_AGENT_PLIST>` |
| File logs | `/tmp/openclaw/openclaw-2026-YYYY-MM-DD.log` |
| Gateway port | 18789 (loopback only, `127.0.0.1`) |
| Dashboard | `http://127.0.0.1:18789/` |
| Skills directory | `~/.openclaw/skills/` |
| Workspace | `~/.openclaw/workspace/` |

## Diagnostic Flow

### Step 0: 30-second triage (is it actually the gateway?)

用户报告"掉线了"时，**先跑这三条命令，30秒内判断问题在哪一层**：

```bash
# 1. 进程还活着吗？
ps aux | grep -i openclaw | grep -v grep

# 2. HTTP 健康吗？
curl -s --max-time 5 http://localhost:18789/health

# 3. 最近的错误是什么？
tail -30 /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log | grep -iE "error|429|403|timeout|socket"
```

**判断矩阵：**

| ps 有进程 | curl 200 | 日志有 429/403 | 结论 |
|-----------|----------|---------------|------|
| ✅ | ✅ | ✅ 429 | **Gateway 正常，上游限流** — 不用重启，等30s自动恢复 |
| ✅ | ✅ | ✅ 403 | **Gateway 正常，provider 配额耗尽** — 切换 primary model |
| ✅ | ✅ | ❌ 无错误 | **Gateway 正常，问题在 Telegram 网络路径** — 看 Telegram Polling 章节 |
| ✅ | ❌ 超时 | — | **Gateway 卡死** — 需要 restart |
| ❌ | — | — | **Gateway 挂了** — 需要 restart |

> ⚠️ **最常见的"假掉线"**：Gateway 进程正常、HTTP 200，但用户感知到无响应。根因通常是上游 429 限流或 Telegram 网络抖动，不是 Gateway 本身的问题。不要一上来就 restart。

### Step 1: Check gateway status

```bash
openclaw gateway status
```

Read the output carefully for these states:
- **`LaunchAgent (loaded)` + `Runtime: running`** → gateway is up
- **`LaunchAgent (not loaded)`** → plist exists but launchd didn't start it
- **`Connectivity probe: failed`** → may still be warming up (wait 30s) or truly broken

### Step 2: If LaunchAgent not loaded

```bash
openclaw gateway restart
```

This re-bootstraps the launchd service. If that fails:
```bash
openclaw gateway stop
# wait 3s, then:
openclaw gateway restart
```

### Step 3: If gateway is running but GUI won't work

**Most likely cause: provider quota exhausted.** Check logs:
```bash
tail -100 /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log | grep -i "quota\|403\|usage limit\|permission_error"
```

If you see `kimi` + `403` + `usage limit`, the Kimi Coding Plan quota is spent.

### Step 4: Switch primary model

Edit `~/.openclaw/openclaw.json`, section `agents.defaults.model`:

```json
"model": {
  "primary": "zai/glm-5.1",
  "fallbacks": [
    "minimax-portal/MiniMax-M2.5-highspeed",
    "kimi/kimi-code",
    "kimi-coding/k2p6"
  ]
}
```

Then restart gateway (see Step 2).

### Step 5: Verify gateway is ready

```bash
# Wait for warm-up (can take 30+ seconds after restart)
sleep 30
openclaw gateway status
```

Look for `"gateway ready"` in the log:
```bash
grep "gateway ready" /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log | tail -1
```

## Model Configuration Reference

Config is at `agents.defaults.model` in `~/.openclaw/openclaw.json`:

| Provider path | Model | Notes |
|---------------|-------|-------|
| `zai/glm-5.1` | GLM 5.1 | **Current primary** (Coding Plan, reliable) |
| `minimax-portal/MiniMax-M2.5-highspeed` | MiniMax M2.5 | Coding Plan, free |
| `kimi/kimi-code` | Kimi Code | Coding Plan, **subject to billing cycle quota** |
| `kimi-coding/k2p6` | Kimi K2.6 | Alternative Kimi |
| `openai-codex/gpt-5.4` | GPT 5.4 | OAuth-based |

Auth profiles are in `auth.profiles` — each has `provider`, `mode` (`api_key` or `oauth`).

## Telegram Polling Diagnostics

Gateway HTTP 200 ≠ Telegram 正常。Gateway 可以健康（`{"ok":true,"status":"live"}`），但 Telegram 长连接持续断开。

### 关键错误码解读

| 日志关键词 | 含义 | 严重度 |
|-----------|------|--------|
| `UND_ERR_SOCKET` | Gateway 与 Telegram 服务器之间 Socket 层失败（网络抖动/防火墙/路由问题） | 🔴 持续性 |
| `Polling stall detected` | Telegram 服务端主动断开长轮询（正常机制，但频繁发生说明连接不稳定） | 🟡 需观察 |
| `chat not found (chat_id=-100...)` | Bot 被踢出群或从未加入群，永久投递失败 | 🔴 需修复 |
| `getUpdates.*failed` | 网络层请求失败（DNS/路由/防火墙） | 🟡 间歇性 |

### 诊断命令

```bash
# Gateway 自身是否存活
curl -s --max-time 5 http://localhost:18789/health

# 最近的 Telegram 相关错误（完整日志）
grep -E "telegram|chat not found|Polling stall|UND_ERR_SOCKET" ~/.openclaw/logs/gateway.err.log | tail -20

# 检查 launchd 是否正确管理 gateway
launchctl list | grep openclaw
# 期望：ai.openclaw.gateway 的 Status 列为数字进程ID（非-6/-48等异常码）
```

### 已知原因

**UND_ERR_SOCKET 最常见根因：**
- 用户的 ISP 对 Telegram API 域名的路由不稳定（国内常见）
- `gateway.err.log` 里的 `fetch fallback: enabling sticky IPv4-only dispatcher` 说明 OpenClaw 已在自动降级到 IPv4，这是正常恢复行为
- 如果 `UND_ERR_SOCKET` 每分钟出现多次，说明网络质量差

**Polling stall 频繁触发：**
- Telegram 服务端每 120-180s 强制断开空闲长连接，Gateway 需要重新建立
- 这是 Telegram API 的正常行为，但频繁 stall 说明每次重连的成功率不稳定
- 消息可能延迟或丢失

### 处理原则

- Gateway HTTP 200 + Telegram 报错 → **Gateway 没坏，是 Telegram 网络路径不稳定**
- 重启 Gateway 可以强制重置所有连接：`launchctl kickstart -k gui/$(id -u)/ai.openclaw.gateway`
- 如果 UND_ERR_SOCKET 持续密集，先确认用户当前网络是否正常（换 WiFi/手机热点测试）

## Common Pitfalls

### ❌ Don't confuse `opencli daemon` with `openclaw gateway`
- `opencli daemon` manages the browser bridge (port 19825) — for `boss search`, browser automation
- `openclaw gateway` manages the agent server (port 18789) — for GUI conversations, agent runs
- They are independent; fixing one doesn't fix the other

### ❌ Don't trust probe immediately after restart
Gateway warm-up can take 30+ seconds. A `timeout` on connectivity probe right after `restart` is normal. Wait and retry.

### ❌ Skills symlink-escape warnings are noisy but harmless
Logs may flood with `Skipping escaped skill path outside its configured root` for tavily-* skills. These are warnings, not errors. The skills still load from their real paths.

### ❌ YAML BAD_ALIAS warnings in SKILL.md
If a skill's SKILL.md has markdown like `scripts/:` in a code block, the YAML parser warns about `Alias ending in :`. Non-fatal but worth noting.

### ⚠️ Kimi Coding Plan has per-cycle quota (403)
Kimi's API returns 403 with `usage limit for this billing cycle` when exhausted. The quota resets at the start of the next cycle. When this happens, switch primary to another provider (zai, minimax) instead of waiting.

### ⚠️ ZAI/GLM has temporary rate limiting (429)
ZAI's GLM API returns 429 with `The service may be temporarily overloaded, please try again later`. This is **different from quota exhaustion** — it's a temporary rate limit, not a billing cycle issue. OpenClaw automatically sets a cooldown window (~30s) and retries. No model switch needed; just wait for cooldown. However, if multiple requests pile up during cooldown, the failover chain kicks in (zai → minimax-portal). The fallback to MiniMax usually succeeds.

**How to distinguish:**
| Code | Provider | Message | Action |
|------|----------|---------|--------|
| 403 | kimi | `usage limit for this billing cycle` | Switch primary model — quota won't reset until next cycle |
| 429 | zai | `temporarily overloaded, please try again later` | Wait ~30s for auto-cooldown — temporary, will recover |

### ⚠️ `openclaw gateway stop` may need bootout fallback
Sometimes `launchctl stop` doesn't fully kill the process. The `stop` command auto-falls back to `bootout` and leaves the service unloaded. This is normal — follow with `restart`.

## Quick Fix Cheat Sheet

```
GUI broken? → openclaw gateway status → if not loaded → openclaw gateway restart
Running but stuck? → check logs for 403/quota → switch primary model → restart
Browser tools broken? → opencli doctor → check daemon on port 19825
```

## See Also

- `boss-zhipin-scraper` skill — uses `opencli boss search/detail` (depends on opencli daemon, not openclaw gateway)
- `hermes-messaging-setup` skill — for Hermes Agent messaging (separate system from OpenClaw)

## Session References

- `references/2026-05-02-gateway-down.md` — LaunchAgent not loaded + Kimi quota exhaustion (403), full error transcripts and fix
- `references/2026-05-07-telegram-polling.md` — Telegram polling failures: UND_ERR_SOCKET, Polling stall, chat not found; gateway HTTP-200 but Telegram path broken
