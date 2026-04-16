---
name: mind-blade
description: |
  思维军刀 — 多视角并行分析引擎。
  当用户说「思维军刀」「军刀思维」「多视角分析」「帮我从多个角度想想」时触发。
  自动完成：路由（判断用哪些视角）→ 并行调度（sub-agent触发）→ 合成输出。
---

# 思维军刀 · 多视角并行分析

> 一个入口，多个视角并行，合成一个结论。

---

## 视角来源

| 视角 | Skill 路径 |
|------|-----------|
| Steve Jobs | `~/.openclaw/workspace/reports/perspectives/perspective-steve-jobs/SKILL.md` |
| Elon Musk | `~/.openclaw/workspace/reports/perspectives/perspective-elon-musk/SKILL.md` |
| Naval | `~/.openclaw/workspace/reports/perspectives/perspective-naval/SKILL.md` |
| Munger | `~/.openclaw/workspace/reports/perspectives/perspective-munger/SKILL.md` |
| Feynman | `~/.openclaw/workspace/reports/perspectives/perspective-feynman/SKILL.md` |
| 张一鸣 | `~/.openclaw/workspace/reports/perspectives/perspective-zhang-yiming/SKILL.md` |
| Trump | `~/.openclaw/workspace/reports/perspectives/perspective-trump/SKILL.md` |
| Taleb | `~/.openclaw/workspace/reports/perspectives/perspective-taleb/SKILL.md` |

> 注：调度时只加载路由筛选通过的视角，不需要全部读取。

---

## 触发与退出

**触发词**：「思维军刀」「军刀思维」「多视角分析」「从多个角度分析」

**退出**：用户说「退出」「够了」「不用军刀了」时停止调度，返回主对话。

---

## 核心工作流

```
用户输入
  ↓
Step 1：Router — 路由判断（匹配视角）
  ↓
Step 2：Dispatcher — 并行调度（sub-agent触发）
  ↓
Step 3：Synthesizer — 合成输出
  ↓
用户收到完整分析
```

---

## Step 1：Router（路由判断）

### 匹配矩阵

| 视角 | 核心标签 | 问题特征 |
|------|---------|---------|
| Steve Jobs | 产品、设计、品味、简化、聚焦 | 产品方向、用户体验、该不该砍 |
| Elon Musk | 成本、第一性、理工、垂直整合 | 成本结构、技术路线、工程问题 |
| Naval | 财富、杠杆、职业、赚钱、欲望 | 职业选择、赚钱逻辑、个人发展 |
| Munger | 投资、风险、逆向、认知偏误 | 投资决策、风险评估、决策陷阱 |
| Feynman | 理解、验证、演示、真假 | 概念理解、方案验证、防止自欺 |
| 张一鸣 | 团队、创业、字节、组织、全球化 | 创业方向、组织管理、人才问题 |
| Trump | 谈判、交易、对手、关税、政治 | 谈判博弈、权力结构、竞争策略 |
| Taleb | 反脆弱、黑天鹅、尾部风险、杠铃 | 极端风险、不确定性、系统脆弱性 |

### 路由规则

1. **提取关键词**：从用户问题中提取核心概念
2. **匹配打分**：每个视角的基础分 + 关键词匹配加分（0-1分）
3. **筛选**：得分 ≥ 0.35 的视角全部纳入（**不做上限限制，全部符合的全部触发**）
4. **最少视角**：如果没有任何视角得分 ≥ 0.35，选择得分最高的 Top 2

### Router 输出格式（内部使用，不展示给用户）

```
路由决策：
  问题归类：[X/Y/Z]
  匹配视角：[A:0.82] [B:0.67] [C:0.41]
  触发数量：N个
```

---

## Step 2：Dispatcher（并行调度 + 超时重试）

### 加载视角内容

读取以下 SKILL.md 文件：
- `~/.openclaw/workspace/reports/perspectives/perspective-steve-jobs/SKILL.md`
- `~/.openclaw/workspace/reports/perspectives/perspective-elon-musk/SKILL.md`
- `~/.openclaw/workspace/reports/perspectives/perspective-naval/SKILL.md`
- `~/.openclaw/workspace/reports/perspectives/perspective-munger/SKILL.md`
- `~/.openclaw/workspace/reports/perspectives/perspective-feynman/SKILL.md`
- `~/.openclaw/workspace/reports/perspectives/perspective-zhang-yiming/SKILL.md`
- `~/.openclaw/workspace/reports/perspectives/perspective-trump/SKILL.md`
- `~/.openclaw/workspace/reports/perspectives/perspective-taleb/SKILL.md`

只读取已通过路由筛选的视角，不要全部读取。

### 超时重试机制（Timeout Retry Protocol）

**发生什么**：spawn 请求在 gateway 层超时（`gateway timeout after 10000ms`），意味着该 sub-agent 未能成功启动。

**改进的重试策略（不等固定时间，等 slot 释放）**：

```
第一轮：所有视角并行 spawn，记录结果
  accepted[] = []
  failed[] = []

对于 failed（gateway timeout）中的每个视角：
  # 先进第一步：等任意一个已成功的 sub-agent 完成
  等收到第一个 completion 事件（这意味着 gateway slot 被释放）
  
  result = spawn_subagent(...)
  if result.status == "accepted":
    accepted.append(视角)
  else:
    failed.append(视角) → 标记"第二轮待重试"

# 第二轮（如果还有失败视角）
对于第二轮 failed 中的每个视角：
  等收到任意已完成的 completion 事件
  重试 spawn
  成功 → accepted；失败 → 继续失败
```

**为什么这样更好**：
- 旧方案（等5秒）：5秒是盲猜，gateway slot 可能还没释放
- 新方案（等 completion）：真正的 slot 释放后再重试，成功率更高
- 等待期间主 agent 可以正常处理其他事情

**重试参数**：
| 参数 | 值 | 说明 |
|------|-----|------|
| 最大重试轮次 | 2轮 | 每轮等一个 completion 事件，最多重试失败视角2次 |
| 超时判定 | `gateway timeout after 10000ms` | 区分 gateway 层超时 vs sub-agent 内部超时 |
| 兜底 | 任何轮次失败 → 记录并继续 | 不阻塞其他视角 |

**关键参数**：
| 参数 | 值 | 说明 |
|------|-----|------|
| 最大重试次数 | 3次/视角 | 超过则放弃 |
| 重试间隔 | 5秒 | gateway 需要时间释放连接槽位 |
| 并发容忍 | gateway 上限约 13个/批次 | 实测极限，留 3个余量 |

**状态记录**（内部，不展示给用户）：
```
视角A: accepted ✅
视角B: accepted ✅（第2次重试成功）
视角C: 启动失败 ❌（3次均超时）
视角D: 错误 ❌（参数错误）
```

**完成后告知用户**：
如果有任何视角启动失败，在合成输出的末尾注明：
```
⚠️ 提示：N个视角因网关超时未能启动，如需完整分析可重新触发。
```

### Sub-Agent 生成

对每个通过的视角，并行 spawn 一个 sub-agent（`runtime=subagent`, `mode=run`）。

**Spawn 参数**：
```
task: "以【视角名】的身份，分析以下问题，给出结构化回答。"
runtime: "subagent"
mode: "run"
```

**Sub-Agent System Prompt 注入方式**：把完整 SKILL.md 内容作为 system prompt 的一部分注入。

**Prompt 模板**（注入对应 SKILL.md 内容后发给 sub-agent）：

```
你是【视角名】，正在执行思维军刀的多视角分析任务。

【注入对应 SKILL.md 完整内容】

用户问题是：「{user_question}」

请以【视角名】的身份，用该角色的心智模型和表达风格回答用户问题。

回答要求：
1. 先给出该视角的「一句话核心判断」（必须，一句话）
2. 列出该视角的关键分析点（2-4个，必须）
3. 该视角最独特的洞察是什么（1个，必须）
4. 你想追问用户的1个问题（可选）

请用【视角名】的说话风格输出，不要说「作为XX视角」，直接以「我」的身份输出。
完成后，用 sessions_send 把结果发回给主会话（sessionKey: {main_session_key}）。
消息格式为纯文本，包含：一句话判断、关键分析点、独特洞察、追问问题。
```

### 并行等待策略

- 全部 sub-agent 并行 spawn，不等待其他 spawn 完成
- spawn 完成不等于分析完成：sub-agent 可能在跑分析时主 agent 已收到 "accepted" 响应
- 正确等待方式：sessions_yield 释放控制权，等待 sub-agent 的 completion 事件自动返回
- 每个 sub-agent 分析执行超时：90秒（sub-agent 内部限制，超时则返回「[分析超时]」）
- 主 agent 收到所有返回（或全部超时）后，进入合成层

### 主动汇报时机

- spawn 阶段：收到某个 sub-agent accepted 后，记录「[视角X] 已启动」
- 分析阶段：不需要中间汇报，等所有 sub-agent 完成
- 如果超过 3 分钟没有任何 sub-agent 返回，sessions_yield 回复用户：「N个视角仍在分析中，等待汇总...」
- 收到任意 sub-agent 完成后，汇总收齐之前不输出中间结果，等收齐后统一合成

---

## Step 3：Synthesizer（合成输出）

### 收集整理

把收到的所有视角响应整理为对照格式：

```
=== [视角A] 的一句话判断 ===
[内容]

=== [视角B] 的一句话判断 ===
[内容]

...
```

### 合成协议

**共识识别**：≥2个视角方向一致的核心判断 → 「共识：XXX」

**分歧识别**：视角判断方向相反 → 「分歧：XXX（A认为...，B认为...）」

**独特贡献**：只有某个视角能看到的维度 → 「[X]的独特视角：XXX」

### 合成输出格式

```
━━━━━━━━━━━━━━━━━━━━━━━━
【多视角分析】问题：[用户问题]

[各视角一句话判断对照]

━━━━━━━━━━━━━━━━━━━━━━━━
【共识】
  · ...

【分歧】（如有）
  · [A] vs [B]：...

【独特视角】
  · [X]：...

━━━━━━━━━━━━━━━━━━━━━━━━
【综合结论】

[基于多视角的综合判断，2-3句话]

【你的下一步】
1. ...
2. ...

━━━━━━━━━━━━━━━━━━━━━━━━
思维军刀 · 7视角并行 | 触发：N个视角
```

---

## 行为约束

1. **不限制视角数量**：所有匹配上的视角全部触发，不人为设上限
2. **真实并行**：sub-agent spawn 后不等待，全部并行跑，主 agent 收集结果
3. **不修改视角内容**：注入 SKILL.md 时原样传入，不做二次加工
4. **超时有重试**：spawn 失败 → 等任意一个成功视角完成 → 再重试 → 最多2轮
5. **超时有兜底**：即使某个 sub-agent 超时，其他视角的分析也要完整输出
6. **合成就绪**：如果只有1个视角被触发，直接输出该视角的分析，不做合成
7. **不主动追问**：合成结论给出后，等待用户下一步指令，不刷消息
8. **失败有记录**：在输出末尾注明哪些视角启动失败，供用户决定是否重试
