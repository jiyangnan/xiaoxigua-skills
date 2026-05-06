# GLM (Z.AI) Provider Quirks

Last verified: 2026-05-02

## API Endpoints

GLM has **two separate endpoint families**. Hermes auto-detects which one your API key can access via `_resolve_zai_base_url()` in `hermes_cli/auth.py`:

| Endpoint | Base URL | Who can use it | Typical models |
|----------|----------|----------------|----------------|
| **Standard PAAS** | `https://api.z.ai/api/paas/v4` | Pay-as-you-go (requires balance) | `glm-4v-plus`, `glm-4v`, `glm-5v-turbo` |
| **Coding Plan** | `https://api.z.ai/api/coding/paas/v4` | Coding Plan subscribers | `glm-5.1`, `glm-4.7` |
| **Standard PAAS (CN)** | `https://open.bigmodel.cn/api/paas/v4` | China region, pay-as-you-go | Same as standard |
| **Coding Plan (CN)** | `https://open.bigmodel.cn/api/coding/paas/v4` | China region, Coding Plan | Same as coding |

**Critical:** These endpoints are **NOT interchangeable**. A Coding Plan key gets 1113 on the standard endpoint and vice versa for models not included in the plan.

## Auto-Detection Logic

When Hermes starts, `_resolve_zai_base_url()` probes endpoints in order:
1. Global PAAS (`/api/paas/v4`) — tries `glm-5`
2. CN PAAS (`/api/paas/v4`) — tries `glm-5`
3. **Coding Global** (`/api/coding/paas/v4`) — tries `glm-5.1`, `glm-5v-turbo`, `glm-4.7`
4. Coding CN — same models

First endpoint that returns HTTP 200 wins. Result is cached in `auth.json` provider state.

**Pitfall:** If `auxiliary.vision.base_url` is explicitly set in `config.yaml`, the "custom" provider path is forced (line 2595 of `auxiliary_client.py`), **bypassing this auto-detection entirely**. The hardcoded URL may point to the wrong endpoint for your plan.

## Model Capability Matrix

### Standard PAAS endpoint (`/api/paas/v4`)

| Model | Text | Vision | Free? | Notes |
|-------|------|--------|-------|-------|
| `glm-4v-flash` | ✅ | ❌ | Yes | **"v" is branding only — no multimodal input** |
| `glm-4v-plus` | ✅ | ✅ | No | Requires balance |
| `glm-4v` / `GLM-4V` | ✅ | ✅ | No | Requires balance |
| `glm-5v-turbo` | ✅ | ✅ | No | Requires balance |
| `glm-5-turbo` | ✅ | ❌ | No | Text-only |
| `glm-4.5-flash` | ✅ | ❌ | No | Default auxiliary model for `zai` |

### Coding Plan endpoint (`/api/coding/paas/v4`)

| Model | Text | Vision | Error if unsupported |
|-------|------|--------|---------------------|
| `glm-5.1` | ✅ | ❌ (silently ignores) | — |
| `glm-4.7` | ✅ | ❌ (1210) | — |
| `glm-5v-turbo` | ❌ | ❌ | 1311 "not included in plan" |
| `glm-4v-plus` | ❌ | ❌ | 1113 "insufficient balance" |
| `glm-4v` | ❌ | ❌ | 1113 "insufficient balance" |

**Key fact: The Coding Plan currently has NO vision-capable models.** `glm-5.1` silently drops image content blocks (returns 200 but says "no image attached"). `glm-4.7` explicitly rejects images with 1210.

## Error Codes

| Code | Meaning | When |
|------|---------|------|
| 1113 | Insufficient balance or no resource package | PAAS balance is 0, or model not on your plan |
| 1210 | 图片输入格式/解析错误 | (1) Image sent to non-vision model, OR (2) Model not available on your endpoint |
| 1211 | Unknown Model | Model name doesn't exist on this endpoint |
| 1214 | messages[X].content[Y].{field} format/type error | Wrong content block structure (e.g. `image_url` as string instead of object) |
| 1311 | Subscription plan does not include this model | Coding Plan key trying to access non-plan model |

## The `auxiliary.vision.base_url` Pitfall

When `config.yaml` has:
```yaml
auxiliary:
  vision:
    provider: zai
    model: glm-5v-turbo
    base_url: https://api.z.ai/api/paas/v4  # ← forces "custom" path
    api_key: <key>
```

Hermes ignores the `zai` provider's auto-detection and creates a raw `OpenAI(base_url=..., api_key=...)` client. This means:
- The Coding Plan's auto-detected endpoint is **never used** for vision
- The hardcoded `/api/paas/v4` may not match your plan's endpoint
- You get 1113 (standard endpoint, no balance) or 1311 (coding endpoint, model not in plan)

**Fix:** Either remove `base_url` and `api_key` from `auxiliary.vision` (let auto-detection handle it), or ensure the URL matches your actual plan endpoint.

## Silent Fallback Trap

When Hermes vision config points to a paid GLM model that's unavailable:
1. Configured model → 429/1311 (unavailable)
2. Hermes `async_call_llm` detects error, falls back to auto vision backends
3. Falls through to OpenRouter/Nous/other providers in `_VISION_AUTO_PROVIDER_ORDER`
4. If no other provider available → falls to `glm-4v-flash` (free, same provider)
5. `glm-4v-flash` receives image → 1210 (doesn't support images)

The 1210 error is from the **fallback model**, not the configured model.

## Image Input Format

GLM's OpenAI-compatible endpoint uses standard `image_url` content blocks:
```json
{
  "type": "image_url",
  "image_url": {
    "url": "data:image/png;base64,..."
  }
}
```

The format itself is correct for vision-capable models. The 1210 error is caused by the model not supporting images, not by the payload structure. Raw base64 (without `data:` prefix) also doesn't work — 1210.

## Diagnostic Commands

```bash
API_KEY=$(grep GLM_API_KEY ~/.hermes/.env | head -1 | cut -d= -f2 | tr -d "'" | tr -d '"')

# 1. Check standard PAAS balance
curl -s "https://api.z.ai/api/paas/v4/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"model":"glm-5v-turbo","messages":[{"role":"user","content":"hi"}],"max_tokens":5}'
# 200 = has balance, 429 1113 = empty

# 2. Check Coding Plan access
curl -s "https://api.z.ai/api/coding/paas/v4/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"model":"glm-5.1","messages":[{"role":"user","content":"hi"}],"max_tokens":5}'
# 200 = Coding Plan active, 429 = not on plan

# 3. Check if Coding Plan includes vision model
curl -s "https://api.z.ai/api/coding/paas/v4/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"model":"glm-5v-turbo","messages":[{"role":"user","content":"hi"}],"max_tokens":5}'
# 1311 = not included in plan

# 4. Test vision on Coding Plan
curl -s "https://api.z.ai/api/coding/paas/v4/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"model":"glm-5.1","messages":[{"role":"user","content":[{"type":"text","text":"describe this"},{"type":"image_url","image_url":{"url":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg=="}}]}],"max_tokens":50}'
# If response says "no image" = model silently ignores images (not vision-capable)

# 5. Check which endpoint Hermes auto-detected
grep -A5 '"zai"' ~/.hermes/auth.json 2>/dev/null
# Look for detected_endpoint or base_url in provider state
```
