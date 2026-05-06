# Telegram Polling Diagnostics — 2026-05-07

## 问题现象

Gateway HTTP 健康检查通过（`{"ok":true,"status":"live"}`），但 Telegram 消息投递异常（延迟/丢失）。

## 诊断命令

```bash
# 1. Gateway 自身是否存活
curl -s --max-time 5 http://localhost:18789/health

# 2. launchd 管理状态
launchctl list | grep openclaw
# 异常状态示例：Status = -6（launchd 失去进程管理）

# 3. Telegram 错误日志
grep -E "telegram|chat not found|Polling stall|UND_ERR_SOCKET" ~/.openclaw/logs/gateway.err.log | tail -30

# 4. 最近 gateway 错误
tail -50 ~/.openclaw/logs/gateway.err.log
```

## 关键错误解码

| 日志关键词 | 含义 | 处理 |
|-----------|------|------|
| `UND_ERR_SOCKET` | Gateway 与 Telegram 服务器 Socket 连接失败（网络抖动/路由/防火墙） | 自动降级 IPv4，通常能恢复；若密集频繁说明网络不稳定 |
| `Polling stall detected` | Telegram 服务端强制断开空闲长连接（正常机制） | 正常行为，但频繁发生说明重连不稳定，消息可能延迟 |
| `chat not found (chat_id=-100...)` | Bot 被踢出群/从未加入/群迁移 | 永久失败，需要用户确认 Bot 在群内且有发消息权限 |
| `getUpdates.*failed` | 网络请求失败（DNS/路由/防火墙拦截） | 间歇性，重启 Gateway 可重置连接 |

## 根因分析（本次案例）

- `UND_ERR_SOCKET` 每 30s 密集出现 → 用户的 ISP 对 `api.telegram.org` 的路由不稳定
- OpenClaw 自动启用 `sticky IPv4-only dispatcher` 作为 fallback，说明已在自动修复
- Gateway 进程本身健康，只是 Telegram 网络路径质量差

## 修复操作

```bash
# 强制重启 Gateway（重置所有连接）
launchctl kickstart -k gui/$(id -u)/ai.openclaw.gateway

# 或完整重启
openclaw gateway stop
sleep 3
openclaw gateway restart
```

## 预防性检查

用户感知"掉线"通常有两种：
1. **Gateway 真的挂了** → HTTP health 返回非 200
2. **Gateway 活着但 Telegram 不通** → HTTP 200 但消息投递失败（本次案例）

**诊断时优先测 HTTP health**，确认 Gateway 本身状态后再查 Telegram 错误日志。
