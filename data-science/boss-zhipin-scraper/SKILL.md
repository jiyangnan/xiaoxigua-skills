---
name: boss-zhipin-scraper
description: 从 Boss直聘 抓取岗位数据用于商业分析。使用 OpenClaw 内置的 opencli boss search 命令，无需浏览器或 CDP。
---

# Boss直聘岗位数据抓取

## ⚠️ 重要：不要用其他方式

以下方式**全部失败**，不要浪费时间：
- ❌ Hermes browser tool → CAPTCHA 拦截
- ❌ Jina AI (r.jina.ai) → 首次可渲染但后续缓存空结果，且无薪资数据
- ❌ Playwright/Puppeteer → macOS Xcode license 问题 + CAPTCHA
- ❌ CDP 连接用户 Chrome → 会打断用户操作，**绝对不要**
- ❌ Firecrawl/curl → API 返回"环境异常"

**唯一正确方式：`opencli boss search` + `opencli boss detail`**

## 基本用法

```bash
opencli boss search "<关键词>" --city "<城市>" --format json --limit 30
```

## 参数

| 参数 | 说明 | 示例 |
|------|------|------|
| `query` | 搜索关键词 | "AI Agent", "AI产品经理", "大模型" |
| `--city` | 城市名或代码 | "北京", "深圳", "101010100" |
| `--experience` | 经验要求 | "应届", "1-3年", "3-5年", "5-10年" |
| `--degree` | 学历要求 | "大专", "本科", "硕士", "博士" |
| `--salary` | 薪资范围 | "3-5K", "15-20K", "30-50K", "50K以上" |
| `--industry` | 行业 | "互联网", "100020" |
| `--page` | 页码 | "1", "2", "3" |
| `--limit` | 结果数 | "15" (默认), "30", "50" |
| `--format` | 输出格式 | `json` (推荐), `table`, `csv`, `yaml`, `md` |

## 输出字段

| 字段 | 说明 | 商业分析价值 |
|------|------|-------------|
| `name` | 岗位名称 | ⭐⭐⭐ 岗位品类识别 |
| `salary` | 薪资范围 | ⭐⭐⭐⭐⭐ 企业预算定价信号 |
| `company` | 公司名称 | ⭐⭐⭐⭐ 标的企业识别 |
| `area` | 工作地点 | ⭐⭐ 地域分布 |
| `experience` | 经验要求 | ⭐⭐⭐ 岗位成熟度 |
| `degree` | 学历要求 | ⭐⭐ |
| `skills` | 技能标签 | ⭐⭐⭐⭐ 技能聚类/交叉信号 |
| `boss` | 招聘者信息 | ⭐ 招聘层级 |
| `url` | 岗位详情页 | ⭐⭐⭐ 可进一步抓取 JD 全文 |

## 常用城市代码

| 城市 | 代码 |
|------|------|
| 北京 | 101010100 |
| 上海 | 101020100 |
| 深圳 | 101280600 |
| 广州 | 101280100 |
| 杭州 | 101210100 |
| 成都 | 101270100 |
| 全国 | 100010000 |

## 写入 Notion 数据库

### Step 1：创建数据库（API 版本必须用 2022-06-28）

⚠️ Notion API `2025-09-03` 版本 `POST /databases` 不返回 properties schema，导致后续写入失败。必须用 `2022-06-28`。

```python
import subprocess, json

NOTION_TOKEN = "ntn_xxx"
PAGE_ID = "父页面ID"

db_schema = {
    "parent": {"page_id": PAGE_ID},
    "title": [{"text": {"content": "AI Agent 产品岗位数据"}}],
    "properties": {
        "岗位名称": {"title": {}},
        "城市": {"select": {"options": [{"name": "北京"}, {"name": "深圳"}, {"name": "其他"}]}},
        "薪资范围": {"rich_text": {}},
        "公司名称": {"rich_text": {}},
        "行业": {"rich_text": {}},
        "公司规模": {"select": {"options": [
            {"name": "20人以下"}, {"name": "20-99人"}, {"name": "100-499人"},
            {"name": "500-999人"}, {"name": "1000-9999人"}, {"name": "10000人以上"}
        ]}},
        "融资阶段": {"select": {"options": [
            {"name": "未融资"}, {"name": "天使轮"}, {"name": "A轮"}, {"name": "B轮"},
            {"name": "C轮"}, {"name": "D轮及以上"}, {"name": "已上市"}, {"name": "不需要融资"}
        ]}},
        "经验要求": {"rich_text": {}},
        "学历要求": {"rich_text": {}},
        "技能标签": {"rich_text": {}},
        "岗位描述": {"rich_text": {}},
        "福利待遇": {"rich_text": {}},
        "招聘者": {"rich_text": {}},
        "地区": {"rich_text": {}},
        "来源链接": {"url": {}},
    }
}

result = subprocess.run([
    "curl", "-s", "-X", "POST", "https://api.notion.com/v1/databases",
    "-H", f"Authorization: Bearer {NOTION_TOKEN}",
    "-H", "Notion-Version: 2022-06-28",
    "-H", "Content-Type: application/json",
    "-d", json.dumps(db_schema, ensure_ascii=False)
], capture_output=True, text=True)

data = json.loads(result.stdout)
DB_ID = data["id"]  # 保存备用
```

### Step 2：合并 detail 数据并写入（每次 1 条，间隔 0.4 秒）

```python
import time

def npost(data):
    cmd = ["curl", "-s", "-X", "POST", "https://api.notion.com/v1/pages",
           "-H", f"Authorization: Bearer {NOTION_TOKEN}",
           "-H", "Notion-Version: 2022-06-28",
           "-H", "Content-Type: application/json",
           "-d", json.dumps(data, ensure_ascii=False)]
    r = subprocess.run(cmd, capture_output=True, text=True, timeout=20)
    return json.loads(r.stdout) if r.stdout else {}

def city_of(j):
    c = j.get("city", "")
    if "北京" in c: return "北京"
    if "深圳" in c: return "深圳"
    return "其他"

def scale_of(s):
    if not s: return None
    m = {"10000": "10000人以上", "1000": "1000-9999人", "500": "500-999人",
         "100": "100-499人", "20": "20-99人"}
    for k, v in m.items():
        if k in s: return v
    return "20人以下"

def stage_of(s):
    if not s: return None
    m = {"上市": "已上市", "D": "D轮及以上", "C": "C轮", "B": "B轮",
         "A": "A轮", "天使": "天使轮", "未融资": "未融资", "不需要": "不需要融资"}
    for k, v in m.items():
        if k in s: return v
    return None

def rt(text, max_len=2000):
    return [] if not text else [{"text": {"content": str(text)[:max_len]}}]

with open("/tmp/product_jobs_merged.json") as f:
    jobs = json.load(f)

for i, job in enumerate(jobs):
    props = {
        "岗位名称": {"title": [{"text": {"content": job["name"][:100]}}]},
        "城市": {"select": {"name": city_of(job)}},
        "薪资范围": {"rich_text": rt(job.get("salary", ""))},
        "公司名称": {"rich_text": rt(job.get("company", ""))},
        "行业": {"rich_text": rt(job.get("industry", ""))},
        "经验要求": {"rich_text": rt(job.get("experience", ""))},
        "学历要求": {"rich_text": rt(job.get("degree", ""))},
        "技能标签": {"rich_text": rt(job.get("skills", ""))},
        "岗位描述": {"rich_text": rt(job.get("description", ""), 2000)},
        "招聘者": {"rich_text": rt(f"{job.get('boss_name','')} · {job.get('boss_title','')}", 200)},
        "地区": {"rich_text": rt(job.get("area", ""))},
        "来源链接": {"url": job.get("url", "")},
    }
    sc = scale_of(job.get("scale", ""))
    if sc: props["公司规模"] = {"select": {"name": sc}}
    st = stage_of(job.get("stage", ""))
    if st: props["融资阶段"] = {"select": {"name": st}}
    wf = job.get("welfare", "")
    if wf: props["福利待遇"] = {"rich_text": rt(wf, 1000)}

    result = npost({"parent": {"database_id": DB_ID}, "properties": props})
    time.sleep(0.4)
```

### 常用城市代码

| 城市 | 代码 |
|------|------|
| 北京 | 101010100 |
| 上海 | 101020100 |
| 深圳 | 101280600 |
| 广州 | 101280100 |
| 杭州 | 101210100 |
| 成都 | 101270100 |
| 全国 | 100010000 |

## 完整示例

### 抓取北京+深圳 AI Agent 产品经理岗位并写入 Notion

```bash
# 1. 搜索
opencli boss search "AI Agent 产品经理" --city "北京" --limit 30 --format json > /tmp/bj_pm1.json
opencli boss search "AI Agent 产品经理" --city "深圳" --limit 30 --format json > /tmp/sz_pm1.json
opencli boss search "AI Agent 产品负责人" --city "北京" --limit 30 --format json > /tmp/bj_pm2.json
opencli boss search "AI Agent 产品负责人" --city "深圳" --limit 30 --format json > /tmp/sz_pm2.json
opencli boss search "AI Agent 产品总监" --city "北京" --limit 15 --format json > /tmp/bj_pm3.json
opencli boss search "AI Agent 产品总监" --city "深圳" --limit 15 --format json > /tmp/sz_pm3.json

# 2. 用上面 Step 2 Python 脚本去重 + 过滤产品类岗位

# 3. 生成 detail 脚本（security_id 从 JSON 的 security_id 字段提取）
# 写入 /tmp/fetch_details.sh，每行一个 opencli boss detail 命令

# 4. 执行 detail 批量抓取（分小批量，每批后等待）

# 5. 用 Step 3 Python 脚本合并 search + detail 数据并写入 Notion
```

## 批量抓取流程

### Step 1：搜索并去重

```bash
opencli boss search "AI Agent 产品经理" --city "北京" --limit 30 --format json > /tmp/bj_pm.json
opencli boss search "AI Agent 产品经理" --city "深圳" --limit 30 --format json > /tmp/sz_pm.json
opencli boss search "AI Agent 产品负责人" --city "北京" --limit 30 --format json > /tmp/bj_pm2.json
opencli boss search "AI Agent 产品负责人" --city "深圳" --limit 30 --format json > /tmp/sz_pm2.json
opencli boss search "AI Agent 产品总监" --city "北京" --limit 15 --format json > /tmp/bj_pm3.json
opencli boss search "AI Agent 产品总监" --city "深圳" --limit 15 --format json > /tmp/sz_pm3.json
```

### Step 2：Python 去重 + 过滤产品类岗位

```python
import json, os

all_files = ['/tmp/bj_pm1.json', '/tmp/bj_pm2.json', '/tmp/bj_pm3.json',
             '/tmp/sz_pm1.json', '/tmp/sz_pm2.json', '/tmp/sz_pm3.json']

seen_urls = set()
product_jobs = []
product_kw = ["产品经理", "产品负责人", "产品总监", "产品专家", "产品"]

for f in all_files:
    if not os.path.exists(f):
        continue
    with open(f) as fh:
        try:
            jobs = json.load(fh)
        except:
            continue
        for job in jobs:
            url = job.get("url", "")
            if not url or url in seen_urls:
                continue
            seen_urls.add(url)
            # 过滤非产品类岗位（如纯技术岗）
            name = job.get("name", "")
            if any(kw in name for kw in product_kw):
                product_jobs.append(job)

print(f"产品类岗位: {len(product_jobs)}")

with open("/tmp/product_jobs.json", "w") as f:
    json.dump(product_jobs, f, ensure_ascii=False, indent=2)
```

### Step 3：批量抓 JD 详情

security_id 在 JSON 中是完整字符串（300+ 字符），逐条抓取：

```bash
opencli boss detail "<完整security_id>" --format json 2>/dev/null > /tmp/detail_0.json
```

**注意：** detail 接口每个请求约 10 秒，大量抓取时分批执行避免超时。示例：

```bash
# 每次执行 5 条，等待 15 秒
for i in $(seq 0 4 30); do
  sed -n "$((i+1)),$((i+5))p" fetch_details.sh | bash 2>/dev/null
  sleep 3
done
```

## 字段映射（Layer 1 定义）

| 字段 | 来源 | 说明 | 商业分析价值 |
|------|------|------|-------------|
| name | search | 岗位名称 | ⭐⭐⭐ 岗位品类 |
| salary | search | 薪资范围 | ⭐⭐⭐⭐⭐ 企业预算信号 |
| company | search | 公司名称 | ⭐⭐⭐⭐ 标的企业 |
| area | search | 工作区域 | ⭐⭐ 地域分布 |
| experience | search | 经验要求 | ⭐⭐⭐ 岗位成熟度 |
| degree | search | 学历要求 | ⭐⭐ |
| skills | search | 技能标签 | ⭐⭐⭐⭐ 技能聚类信号 |
| security_id | search | Boss内部ID | 用于detail接口 |
| url | search | 职位详情链接 | 可进一步抓取 |
| **以下字段仅 detail 有** | | | |
| description | detail | JD 全文（职责+要求） | ⭐⭐⭐⭐⭐ 生意信号核心 |
| industry | detail | 公司行业 | ⭐⭐⭐⭐ 行业分布 |
| scale | detail | 公司规模 | ⭐⭐⭐ 供给能力 |
| stage | detail | 融资阶段 | ⭐⭐⭐ 生命周期阶段 |
| welfare | detail | 福利待遇 | ⭐⭐ 竞争溢价 |
| boss_name | detail | 招聘者姓名 | ⭐ 招聘方层级 |
| boss_title | detail | 招聘者职位 | ⭐ |

---

## ⚠️ Cookie 超时机制（2026-05-02 实测）

**不是 IP 封禁，是 Cookie 3 小时超时。**

### 现象
- Chrome 长时间不操作 Boss 直聘后（约3小时），Cookie 失效
- 任何操作重定向到 `https://www.zhipin.com/web/passport/zp/verify.html`
- AppleScript 执行 JavaScript 开始返回空字符串（页面 DOM 已变化）

### 识别方法
```bash
# AppleScript 检查当前 URL
tell application "Google Chrome"
  tell window 1
    tell active tab
      set u to URL
      return u  # 如果包含 "verify.html" 则 Cookie 已失效
    end tell
  end tell
end tell
```

### 解决方案：Cookie 保活机制
每隔约 50 分钟执行一次浏览器操作（XHR 心跳或页面刷新），保持 Cookie 活跃。

```python
# cronjob 示例：每50分钟保活一次
# 访问 Boss 直聘聊天页，防止 Cookie 过期
prompt_skill = "browser"
```

### AppleScript 执行时注意
- 当 Chrome 在 verify.html 时，`execute javascript` 返回 `missing value`
- 先用 `URL of active tab` 检查页面状态，再决定是否执行 JS

---

## 🔧 Vision 模块修复：MiniMax VLM Bridge（2026-05-02）

### 问题现象
`vision_analyze` 返回 400 错误（GLM 返回 1210/1113，MiniMax M2.7 静默忽略图片）。

### 根因
两个主力 Coding Plan **都不支持图片输入**：
- **GLM Coding Plan**（`/api/coding/paas/v4`）：只有 `glm-5-turbo`、`glm-5.1`、`glm-4.7` 等纯文本模型，无一支持 multimodal 图片
- **MiniMax Token Plan**：`/v1/text/chatcompletion_v2` 上只有 M2.x 系列文本模型，无 VLM

### 解决方案：Bridge 模式

MiniMax 有专属 VLM API（`https://api.minimaxi.com/v1/coding_plan/vlm`），但它不是 OpenAI-compatible 格式。Hermes vision 模块要求 OpenAI chat completions 格式，所以要建 bridge。

**Bridge 脚本位置：** `~/.hermes/scripts/minimax_vlm_bridge.py`

**Bridge 核心逻辑：**
```python
# MiniMax VLM API 格式（接受）
{"prompt": "...", "image_url": "data:image/png;base64,..."}

# 返回格式
{"content": "描述文字", "base_resp": {"status_code": 0}}

# Hermes / OpenAI 格式（需要转发）
{"model": "minimax-vlm", "messages": [{"role": "user", "content": [
    {"type": "text", "text": "..."},
    {"type": "image_url", "image_url": {"url": "data:image/...;base64,..."}}
]}]}
```

**Bridge 转发逻辑（`/v1/chat/completions`）：**
1. 从 OpenAI content blocks 提取 `image_url.url`（支持 data URL 和裸 base64）
2. 抽取 text prompt
3. 拼装 MiniMax VLM 请求格式 → POST 到 `api.minimaxi.com`
4. 从 response 提取 `content` 字段
5. 包装成 OpenAI chat completion 响应格式返回

### Hermes Vision Config 指向 Bridge

```yaml
auxiliary:
  vision:
    provider: custom
    model: minimax-vlm
    base_url: http://127.0.0.1:5100/v1
    api_key: minimax-bridge   # 任意，bridge 不验证
    timeout: 120
```

### Bridge 自启（macOS launchd）

```xml
<!-- ~/Library/LaunchAgents/com.hermes.minimax-vlm-bridge.plist -->
<key>RunAtLoad</key><true/>
<key>KeepAlive</key><true/>
```

**管理命令：**
```bash
launchctl load ~/Library/LaunchAgents/com.hermes.minimax-vlm-bridge.plist

The bridge script itself lives at `~/.hermes/scripts/minimax_vlm_bridge.py` — no need to re-create it fresh each session.
launchctl unload ~/Library/LaunchAgents/com.hermes.minimax-vlm-bridge.plist
launchctl list | grep minimax
```

### API 探测命令（未来调试类似问题用）

```bash
# MiniMax VLM endpoint 测试
curl -s https://api.minimaxi.com/v1/coding_plan/vlm \
  -H "Authorization: Bearer $MINIMAX_PORTAL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"What?","image_url":"data:image/png;base64,..."}'

# GLM Coding Plan VLM 测试
curl -s https://api.z.ai/api/coding/paas/v4/chat/completions \
  -H "Authorization: Bearer $GLM_API_KEY" \
  -d '{"model":"glm-5v-turbo","messages":[{"role":"user","content":"hi"}],"max_tokens":5}'
# 1311 = Coding Plan 不包含此模型；1113 = 余额不足
```

---

## 🔧 AppleScript 浏览器自动化踩坑（2026-05-02 实测）

### Boss 直聘页面关键元素定位

| 元素 | 选择器 | 备注 |
|------|--------|------|
| 聊天输入框 | `div.chat-input` | contenteditable div |
| 发送按钮 | `button` 文本含"发送" | 需先 `removeAttribute('disabled')` 再 click |
| 送达标志 | 页面中的 `[送达]` | 不是"已送达" |
| 立即沟通（岗位页）| `a` 文本含"立即沟通" | 是 `<a>` 不是 `<button>` |
| 聊天列表项 | `.chat-user.v2` | 点击需双击 dblclick |
| 新招呼 tab | tab 文本 == "新招呼" | |

### ⚠️ Vue SPA 路由点击失效
Boss 直聘是 Vue SPA，`element.click()` 调度到 `.chat-user.v2` div **不会触发路由导航**（div 上没有 onclick，事件被 Vue 委托到根实例）。

**解决方案**：双击 dblclick 或直接导航到聊天 URL：
```javascript
// 直接导航到与某人的聊天页
window.location.href = `https://www.zhipin.com/web/geek/chat?mateId=${mateId}`
```

### 寻找没发过消息的 Boss
1. 进入消息页 → 点"新招呼" tab → 都是对方发过消息但我没回复的（适合测试）
2. **更理想**：从 Google 搜索新岗位（`site:zhipin.com/job_detail`），点进去发消息，完全没沟通过

### AppleScript 消息传递
复杂引号的 JS 在 AppleScript 中执行会失败。用 `encodeURIComponent` 把消息嵌入 JS：
```applescript
-- 错误：引号转义地狱
set js to "fillChat('你好，\"测试\"消息')"  -- 引号会冲突

-- 正确：消息用 encodeURIComponent 注入
set encodedMsg to do shell script "python3 -c \"import urllib.parse; print(urllib.parse.quote('你好，测试消息'))\""
set js to "fillChat(decodeURIComponent('" & encodedMsg & "'))"
```

### opencli browser vs 用户 Chrome
- `opencli browser` 是独立浏览器实例，与用户 Chrome **不同**
- Cookie 不共享，不能用于操作用户已登录的会话
- 使用 `opencli boss search` 抓数据，不需要浏览器