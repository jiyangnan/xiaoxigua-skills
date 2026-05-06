---
name: business-radar
description: 基于Boss直聘岗位数据的商业雷达分析。4模块框架：行业热力图 + 能力画像 + 供给缺口 + 商业验证 → 机会矩阵。回答"做什么"和"做给谁"两个核心问题。
---

# 商业雷达分析框架

## 核心逻辑

Boss直聘的岗位数据 = 企业预算的公开账本。企业愿意花多少钱招什么样的人，直接反映他们认为什么能力有价值、多急迫。

**回答两个问题：**
1. **做什么？** → 哪些 AI 应用方向有真实的企业付费意愿
2. **做给谁？** → 哪些行业的 AI 改造有需求但缺供给（= 创业机会）

## 前置依赖

- `opencli boss search` 已安装且可用（参考 boss-zhipin-scraper skill）
- Notion API Token（用于存储数据和报告）
- Python 3.11+

## 4模块分析框架

### Module 1：行业投入热力图

> 回答"哪些行业在真金白银投 AI 产品能力"

**输入：** 行业 + 薪资范围 + 岗位数
**产出：** 按行业排名的投入强度

**指标：**
- `行业岗位数` — 多少家公司在招（需求广度）
- `行业薪资中位数` — 愿意付多少钱（需求强度）
- `AI投入指数` = 岗位数 × 薪资中位数（综合投入量）

**判断规则：**

| 岗位数 | 薪资水位 | 含义 |
|--------|---------|------|
| 高 | 高 | AI 改造主战场，需求强但可能竞争激烈 |
| 高 | 低 | 已进入成熟期，通用能力内卷 |
| 低 | 高 | 小众但愿意砸钱，可能是高价值利基市场 |
| 低 | 低 | 早期试探，不值得优先关注 |

### Module 2：能力需求画像

> 回答"企业具体想让 AI 产品做什么"

**输入：** 岗位名称 + 技能标签 + JD全文（如有）
**产出：** 能力方向 × 出现频率 × 关联薪资

**关键词分类：**
- `Agent/智能体`：Agent、智能体、工作流、Tool Use、Function Calling、自动化
- `大模型/LLM`：大模型、LLM、GPT、Claude、模型训练、微调、fine-tun、prompt
- `RAG/知识库`：RAG、知识库、向量、检索、embedding、知识图谱
- `推荐/搜索`：推荐、搜索、召回、排序、个性化
- `对话/NLP`：对话、NLP、自然语言、语义、意图、文本、客服
- `数据/AI`：数据、分析、挖掘、预测、风控、算法、机器学习、深度学习
- `电商/零售`：电商、跨境、店铺、Amazon、独立站、选品、供应链
- `金融`：金融、银行、保险、风控、证券、支付、信贷、合规
- `教育`：教育、学习、课程、题库、教学
- `医疗`：医疗、健康、医药、诊断、影像
- `汽车/出行`：汽车、自动驾驶、车载、出行、交通
- `硬件/IoT`：硬件、IoT、物联网、嵌入式、芯片、机器人
- `广告/营销`：广告、营销、投放、增长、品牌、流量、ROI
- `SaaS/企业服务`：SaaS、企业、B端、toB、ERP、CRM、OA、HR、协同
- `内容/AIGC`：AIGC、生成、写作、创作、图文、视频、数字人、虚拟

**关键指标：**
- `能力热力` = 关键词在所有岗位中的出现次数
- `薪资溢价` = 包含该关键词的岗位 vs 不包含的岗位，薪资差
- `经验门槛` = 包含该关键词的岗位平均经验要求

### Module 3：供给缺口雷达（核心）

> 回答"哪里有钱招不到人"= 创业机会

**指标：**
```
供给缺口指数 = 平均最高薪资 × (平均经验要求/10) × log(岗位数+1)
```
- 薪资高 = 企业愿意花钱
- 经验要求高 = 合格人才少
- 岗位数多 = 不是个别企业，是行业性需求

**判断规则：**
- 高供给缺口 + 具体能力方向 → 高确定性创业机会
- 高供给缺口 + 模糊能力方向 → 需求存在但场景不清晰，需进一步调研
- 低供给缺口 → 人才充裕，不需要外部解决方案

### Module 4：商业验证信号

> 回答"哪些方向已经不是 POC，而是真要赚钱"

**商业关键词：** 转化率、ROI、营收、GMV、DAU、MAU、留存、付费、商业化、变现、成本降低、效率提升、收入、利润、销售额、复购、增长、获客、KPI、考核

**指标：**
- `商业验证度` = JD 中出现商业关键词的岗位占比
- 高商业验证度 = 企业已经在算账了，不是盲目试水
- 低商业验证度 = 还在探索阶段，风险较高

**注意：** 需要JD全文数据。如果大部分岗位没有JD（仅opencli search无detail），此模块信号弱。

## 最终产出：机会矩阵

```
            商业验证度高          商业验证度低
供给缺口大  ⭐ 优先级 1           🔶 优先级 2
           （已验证的刚需缺口）    （强需求但需验证商业模式）
供给缺口小  🔷 优先级 3           ⬜ 不关注
           （成熟市场，红海）      （早期试探）
```

## 数据处理代码

### 薪资解析

```python
import re

def parse_salary(salary_str):
    """解析薪资字符串为 (min_K, max_K, unit)"""
    if not salary_str:
        return None, None, "unknown"
    s = salary_str.strip()
    # 日薪: 200-250元/天 → 转月薪
    m = re.match(r'(\d+)-(\d+)元/天', s)
    if m:
        return int(m.group(1)) * 22 / 1000, int(m.group(2)) * 22 / 1000, "daily"
    # 月薪K: 30-55K, 100-200K·15薪
    m = re.match(r'(\d+)-(\d+)K', s)
    if m:
        return int(m.group(1)), int(m.group(2)), "monthly"
    # 月薪元: 8000-15000元/月
    m = re.match(r'(\d+)-(\d+)元/月', s)
    if m:
        return int(m.group(1)) / 1000, int(m.group(2)) / 1000, "monthly"
    # 单K: 100K
    m = re.match(r'(\d+)K', s)
    if m:
        return int(m.group(1)), int(m.group(1)), "monthly"
    return None, None, "unknown"
```

### 经验解析

```python
def parse_experience(exp_str):
    """解析经验要求为年数中值"""
    if not exp_str:
        return None
    m = re.search(r'(\d+)-(\d+)年', exp_str)
    if m:
        return (int(m.group(1)) + int(m.group(2))) / 2
    m = re.search(r'(\d+)年以上', exp_str)
    if m:
        return int(m.group(1)) + 1
    if '不限' in exp_str:
        return 0
    if '应届' in exp_str or '在校' in exp_str:
        return 0
    return None
```

### 行业推断（当数据无行业字段时）

opencli boss search 结果不含行业字段。需通过岗位名+公司名推断：

```python
COMPANY_INDUSTRY_MAP = {
    "腾讯": "互联网", "字节跳动": "互联网", "百度": "互联网", "美团": "互联网",
    "京东": "互联网", "快手": "互联网", "网易": "互联网", "迅雷": "互联网",
    "金蝶": "企业服务", "用友": "企业服务",
    "店小秘": "跨境电商", "Shein": "跨境电商", "SHEIN": "跨境电商",
    "顺丰": "物流", "货拉拉": "物流",
    "比亚迪": "汽车", "宁德时代": "新能源",
    "商汤": "人工智能", "优必选": "机器人", "奥比中光": "人工智能",
    "追觅": "智能硬件", "绿联": "智能硬件", "影石": "智能硬件",
    "同花顺": "金融科技", "深蓝保": "金融科技",
    "TCL": "智能硬件", "华宝新能": "新能源",
    # ... 根据数据持续补充
}

# 统一行业分类（合并细分类）
INDUSTRY_MAP = {
    "互联网": "互联网/平台", "科技/企业服务": "企业服务", "企业服务": "企业服务",
    "其他科技": "企业服务", "人工智能": "AI原生", "智能硬件": "智能硬件",
    "跨境电商": "电商/零售", "电子商务": "电商/零售", "金融科技": "金融",
    "广告营销": "广告营销", "教育": "教育", "医疗健康": "医疗健康",
    "汽车/新能源": "汽车/新能源", "物流": "物流",
}
```

### 能力方向薪资溢价计算

```python
def calc_ability_premium(jobs, ability_keywords, label):
    """计算特定能力方向的薪资溢价"""
    matched, unmatched = [], []
    for job in jobs:
        text = f"{job.get('name','')} {job.get('skills','')} {job.get('jd','')}".lower()
        sal_min, sal_max, unit = parse_salary(job.get("salary", ""))
        if sal_min is not None and unit == "monthly":
            mid = (sal_min + sal_max) / 2
            if any(kw.lower() in text for kw in ability_keywords):
                matched.append(mid)
            else:
                unmatched.append(mid)
    if matched and unmatched:
        avg_matched = sum(matched) / len(matched)
        avg_unmatched = sum(unmatched) / len(unmatched)
        premium = avg_matched - avg_unmatched
        pct = (avg_matched / avg_unmatched - 1) * 100
        return avg_matched, avg_unmatched, premium, pct
    return None
```

## 执行流程

### Phase 1: 数据采集

```bash
# 多关键词搜索，扩大覆盖面
keywords = ["AI产品经理", "大模型产品经理", "AI产品总监", "AI产品负责人", "智能产品经理"]
city = "深圳"

for kw in keywords:
    opencli boss search "$kw" --city "$city" --format json --limit 100 > /tmp/sz_${kw}.json
```

### Phase 2: 合并去重

```python
# 按 URL 去重
seen = set()
unique = []
for job in all_data:
    url = job.get("url", "")
    if url and url not in seen:
        seen.add(url)
        unique.append(job)
```

### Phase 3: 逐模块分析

1. Module 1: 按 (推断) 行业聚合 → 计算投入指数
2. Module 2: 按 Ability Category 关键词匹配 → 计算热力+溢价
3. Module 3: 计算供给缺口指数
4. Module 4: JD 商业关键词匹配 → 计算验证度

### Phase 4: 构建机会矩阵

交叉 Module 1-3 的结果，用阈值划分象限。阈值基于数据中位数动态计算。

### Phase 5: 输出报告

- 写入 Notion（推荐，结构化展示）
- 或直接在聊天中呈现

## Notion 报告生成

```python
import http.client, json

NOTION_TOKEN = "ntn_xxx"
PARENT_PAGE_ID = "xxx"

def create_report_page(parent_id, title, blocks):
    conn = http.client.HTTPSConnection("api.notion.com", timeout=30)
    headers = {
        "Authorization": f"Bearer {NOTION_TOKEN}",
        "Notion-Version": "2022-06-28",  # 必须用此版本
        "Content-Type": "application/json"
    }
    payload = json.dumps({
        "parent": {"page_id": parent_id},
        "icon": {"type": "emoji", "emoji": "📊"},
        "properties": {"title": {"title": [{"text": {"content": title}}]}},
        "children": blocks
    })
    conn.request("POST", "/v1/pages", body=payload, headers=headers)
    resp = conn.getresponse()
    data = json.loads(resp.read())
    conn.close()
    return data
```

## Pitfalls

1. **opencli 输出含控制字符** → `json.loads(raw, strict=False)` 或正则清理
2. **Notion API 2025 版本创建数据库 properties 不生效** → 必须用 `2022-06-28`
3. **Notion DELETE block 需要完整 UUID** → block ID 截断会导致 400 错误
4. **opencli boss search 无行业字段** → 必须通过岗位名+公司名推断
5. **薪资单位不一致** → 有 K/月、元/月、元/天 三种格式，必须统一转换
6. **Notion 薪资显示"15000K"** → 月薪元转K时忘记除以1000导致
7. **商业验证模块需要JD全文** → 仅 search 数据不够，需要 detail 数据才有 JD
8. **execute_code 中不要用 `subprocess.run(["grep", "-r", ...])`** → node_modules 等大目录会超时，用 `search_files` 工具代替
