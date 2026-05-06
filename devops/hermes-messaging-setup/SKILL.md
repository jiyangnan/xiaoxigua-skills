---
name: hermes-messaging-setup
description: Troubleshoot and configure Hermes Agent messaging channels (Telegram, Discord, Feishu, WeChat/Weixin, etc.). Use when send_message fails, platform deps are missing, or channels need setup/testing.
version: 1.0.0
metadata:
  hermes:
    tags: [hermes, messaging, telegram, discord, feishu, weixin, troubleshooting]
---

# Hermes Messaging Channel Setup & Troubleshooting

## Platform Names Reference

The `send_message` tool uses these exact platform identifiers:

| Platform | Target format | Notes |
|----------|---------------|-------|
| Telegram | `telegram:CHAT_ID` or `telegram:CHAT_ID:TOPIC_ID` | Supergroups use negative IDs |
| Discord | `discord:CHANNEL_ID` or `discord:CHANNEL_ID:THREAD_ID` | |
| Feishu (飞书) | `feishu:CHAT_ID` | |
| WeChat (微信) | `weixin` or `wecom` | **NOT** `wechat` |
| Slack | `slack:CHANNEL_ID` | |
| Signal | `signal:+PHONE` | |
| WhatsApp | `whatsapp:+PHONE` | |
| Matrix | `matrix:ROOM_ID:SERVER` | |
| DingTalk | `dingtalk:CHAT_ID` | |
| Email | `email:ADDRESS` | |
| SMS | `sms:+PHONE` | |

## Dependency Installation (CRITICAL)

Hermes may require platform-specific Python packages. **The key pitfall: you must install to the SAME Python that Hermes is running on.**

### Step 1: Find the actual Hermes Python

```bash
ps aux | grep -i hermes | grep -v grep
```

Look for the Python binary path in the process command. On this system:
- Hermes runs on: `/opt/homebrew/Cellar/python@3.11/3.11.14_1/Frameworks/Python.framework/Versions/3.11/Resources/Python.app/Contents/MacOS/Python`
- System default `pip` may point to Python 3.9 → **packages installed there will NOT be visible to Hermes**

### Step 2: Install using the correct Python

```bash
# WRONG — may install to wrong Python version
pip install python-telegram-bot

# RIGHT — use the exact Python binary Hermes uses
/opt/homebrew/Cellar/python@3.11/.../Python -m pip install python-telegram-bot
```

Or more portably:
```bash
# Find the Python binary from the running Hermes process
HERMES_PYTHON=$(ps aux | grep 'hermes' | grep -v grep | head -1 | grep -o '/[^ ]*Python[^ ]*' | head -1)
$HERMES_PYTHON -m pip install python-telegram-bot
```

### Step 3: Restart Hermes

After installing dependencies, the running Hermes process must be restarted to load the new packages. In gateway mode:
```
/restart
```
Or restart the service:
```bash
hermes gateway restart
```

## Per-Platform Dependency Checklist

| Platform | Required pip package | Config needed |
|----------|---------------------|---------------|
| Telegram | `python-telegram-bot` | `TELEGRAM_BOT_TOKEN` in .env |
| Discord | (bundled) | `DISCORD_BOT_TOKEN` in .env, Message Content Intent enabled |
| Feishu | `hermes-agent[feishu]` or lark SDK | Feishu app credentials in config |
| Weixin | (bundled via iLink) | WeChat/iLink config in config.yaml |
| Slack | (bundled) | `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN` in .env |

## Common Errors & Fixes

### "python-telegram-bot not installed"
- Install to the correct Python (see Step 2 above)
- Restart Hermes after install

### "Unknown platform: wechat"
- Use `weixin` instead of `wechat`
- Corporate WeChat uses `wecom` or `wecom_callback`

### "Feishu dependencies not installed"
- Check if lark/oapi SDK is available: `pip list | grep -i lark`
- May need manual SDK installation from Feishu docs

### "Weixin send failed: iLink sendmessage error"
- Check config.yaml for WeChat/iLink configuration
- Verify credentials and session tokens are valid
- May need to re-scan QR code for WeChat login

### Discord bot silent in channels
- Must enable **Message Content Intent** in Discord Developer Portal → Bot → Privileged Gateway Intents

## STT / Voice Transcription Setup

Hermes auto-transcribes voice messages via `tools/transcription_tools.py`. The provider is set in `config.yaml` under the `stt:` key.

### config.yaml STT section

```yaml
stt:
  enabled: true
  provider: local        # local | groq | openai | mistral | xai
  local:
    model: base          # tiny, base, small, medium, large-v3
    language: ''         # '' = auto-detect; 'zh' for Chinese, etc.
```

### Provider priority (auto-detect when `provider` not set)

local (faster-whisper) > groq > openai > mistral > xai

### CRITICAL: Install faster-whisper to the Hermes venv

The #1 pitfall: `pip install faster-whisper` installs to system Python, but Hermes gateway runs in its own venv. The package won't be found.

```bash
# WRONG — installs to system Python
pip install faster-whisper

# RIGHT — install to the Hermes venv
~/.hermes/hermes-agent/venv/bin/python3 -m pip install faster-whisper

# If pip is missing from the venv (common on uv-created venvs):
~/.hermes/hermes-agent/venv/bin/python3 -m ensurepip
~/.hermes/hermes-agent/venv/bin/python3 -m pip install faster-whisper
```

### Verify STT is working

```bash
# 1. Check faster-whisper is importable from Hermes venv
~/.hermes/hermes-agent/venv/bin/python3 -c "from faster_whisper import WhisperModel; print('OK')"

# 2. Check config is correct
grep -A 10 "^stt:" ~/.hermes/config.yaml

# 3. Test transcription directly
~/.hermes/hermes-agent/venv/bin/python3 -c "
from tools.transcription_tools import transcribe_audio
result = transcribe_audio('/path/to/test.ogg')
print(result)
"
```

### STT still not working after install?

- **Restart the gateway**: `/restart` — the gateway process must reload to pick up the newly installed package
- **Check logs**: `hermes logs --level DEBUG` — look for "faster-whisper not installed" or "No STT provider"
- **Model download**: first transcription auto-downloads the model (~150 MB for `base`), ensure disk space and network

### Error: "no STT provider is configured"

This means `_get_provider()` returned `"none"`. Causes:
1. faster-whisper not importable in the running Python → install to venv (see above)
2. `stt.enabled: false` in config → set to `true`
3. No local whisper binary AND no cloud API keys set → install faster-whisper or set GROQ_API_KEY / OPENAI_API_KEY

## Testing All Channels

When asked to test messaging channels, use this pattern:

```
send_message(action='list')  # Check available targets first

# Then send test messages using stored channel IDs
send_message(action='send', target='telegram:CHAT_ID', message='Test from <Agent>')
send_message(action='send', target='discord:CHANNEL_ID', message='Test from <Agent>')
# etc.
```

## This System's Channel IDs

(These are stored in memory — refer to memory for current values)

- Telegram: group `<TG_GROUP_ID>`, topic `2`
- Discord: `<DISCORD_CHANNEL_ID>`
- Feishu: `<FEISHU_CHAT_ID>`
