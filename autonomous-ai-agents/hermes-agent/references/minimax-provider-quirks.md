# MiniMax Provider Quirks

Last verified: 2026-05-02

## API Endpoints

| Endpoint | Base URL | Purpose |
|----------|----------|---------|
| **v1 (OpenAI-compatible)** | `https://api.minimax.chat/v1/chat/completions` | Standard chat |
| **v2 (native)** | `https://api.minimax.chat/v1/text/chatcompletion_v2` | MiniMax native format, supports more models |
| **Models list** | `https://api.minimax.chat/v1/models` | Returns available models for your plan |

**Auth env var:** `MINIMAX_PORTAL_API_KEY`

## Coding Plan Model Availability

The MiniMax Coding Plan (accessed via `MINIMAX_PORTAL_API_KEY`) has a very limited model set:

| Model | v1 API | v2 API | Coding Plan? | Vision? |
|-------|--------|--------|-------------|---------|
| `MiniMax-M2.7` | ✅ | ✅ | ✅ | ❌ (silently ignores images) |
| `MiniMax-M2.7-highspeed` | ✅ | ✅ | ✅ | ❌ |
| `MiniMax-M2.5` | ✅ | ✅ | ✅ | ❌ |
| `MiniMax-M2.5-highspeed` | ✅ | ✅ | ✅ | ❌ |
| `MiniMax-M2.1` | ✅ | ✅ | ✅ | ❌ |
| `MiniMax-M2.1-highspeed` | ✅ | ✅ | ✅ | ❌ |
| `MiniMax-M2` | ✅ | ✅ | ✅ | ❌ |
| `MiniMax-M1` | ✅ | ✅ | ❌ (2061) | Unknown |
| `MiniMax-Text-01` | ✅ | ✅ | ❌ (2061) | Unknown |
| `abab6.5s-chat` | ❌ | ✅ (exists) | ❌ (2061) | Was VLM but plan-excluded |

**Key fact: MiniMax Coding Plan currently has NO vision-capable models.** The `/v1/models` endpoint only returns 7 M-series text models. VLM models (`coding-plan-vlm`, `MiniMax-VLM-01`, etc.) return 2013 "unknown model".

### About `coding-plan-vlm`

The model name `coding-plan-vlm` was mentioned in MiniMax Coding Plan documentation but does NOT exist on the public API (returns 2013 on both v1 and v2 endpoints). It may be:
- Available only in MiniMax's web IDE / desktop app (not via API)
- A model name that hasn't been deployed to the API yet
- Internal branding that doesn't map to an API model ID

## Error Codes

| HTTP | Code | Meaning |
|------|------|---------|
| 400 | 2013 | "invalid params, unknown model 'X'" — model doesn't exist on this endpoint |
| 500 | 2061 | "your current token plan not support model, X" — model exists but not in your plan |

Note: MiniMax returns HTTP 200 even for errors in v2 API — check `base_resp.status_code` or `choices: null`.

## Image Input Format

MiniMax's OpenAI-compatible v1 endpoint uses standard `image_url` blocks (same as OpenAI), but **no Coding Plan model actually processes images**. They silently ignore the image block and respond to the text portion only.

## Diagnostic Commands

```bash
MINIMAX_KEY=$(grep MINIMAX_PORTAL_API_KEY ~/.hermes/.env | cut -d= -f2 | tr -d "'" | tr -d '"')

# 1. List available models
curl -s "https://api.minimax.chat/v1/models" \
  -H "Authorization: Bearer $MINIMAX_KEY" | python3 -m json.tool

# 2. Test text (control)
curl -s "https://api.minimax.chat/v1/chat/completions" \
  -H "Authorization: Bearer $MINIMAX_KEY" \
  -d '{"model":"MiniMax-M2.7","messages":[{"role":"user","content":"hi"}],"max_tokens":10}'

# 3. Test specific model availability
curl -s "https://api.minimax.chat/v1/text/chatcompletion_v2" \
  -H "Authorization: Bearer $MINIMAX_KEY" \
  -d '{"model":"MODEL_NAME","messages":[{"role":"user","content":"hi"}],"max_tokens":5}'
# 2013 = unknown model, 2061 = exists but not in plan, 200 with content = works
```
