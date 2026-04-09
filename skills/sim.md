---
name: sim
description: 投资训练模拟器 — 启动新训练或恢复已有训练session。用法：/sim [股票名] [起始年份]，或无参数恢复已有session
---

# 投资训练模拟器 — 入口技能

当用户调用 `/sim` 时，按以下逻辑执行。

---

## 入口路由

解析用户输入，判断属于以下三种情况之一：

### 情况1：带参数（如 `/sim 宁德时代 2018` 或 `/sim NVDA 2020`）

- 从参数中提取 **股票名称** 和 **起始年份**
- 直接进入 → **新建 Session 流程**

### 情况2：无参数，存在已有 session

- 用 Glob 工具扫描 `sessions/*/state.json`
- 读取每个 `state.json`，列出所有 session 的摘要信息：
  - 股票名称
  - Ticker
  - 起始日期
  - 当前模拟日期
  - 状态（active / paused / completed）
- 让用户选择：
  - 输入编号恢复某个 session
  - 或输入新的股票名称 + 年份开始新训练

### 情况3：无参数，且无已有 session

- 提示用户输入股票名称和起始年份，例如：
  > 请输入你想训练的股票和起始年份，例如：`宁德时代 2018` 或 `NVDA 2020`

---

## 新建 Session 流程

### 第1步：确认股票信息

根据用户输入确认 ticker 和所属市场（A股 / 美股）：

- **A股**：使用妙想 Skill 脚本（mx-finance-data）查询确认股票代码和全称，例如：`python3 ~/skills/mx-finance-data/scripts/get_data.py --query "宁德时代 股票代码"`
- **美股**：使用 yfinance 或 FMP API 确认 ticker 有效性
- **无法自动判断时**：向用户确认具体是哪只股票、哪个市场

确认后记录：`stock_name`、`ticker`、`market`（A / US）

### 第2步：创建 session 目录

目录结构：

```
sessions/{股票名}_{起始年}_{YYYYMMDD_HHMMSS}/
├── cache/
├── state.json
├── timeline.json        （备课后生成）
├── predictions.jsonl    （用户预测记录）
└── actuals.jsonl        （实际结果记录）
```

使用 Bash 工具执行 `mkdir -p` 创建目录及 `cache/` 子目录。

### 第3步：初始化 state.json

写入初始状态：

```json
{
  "stock": "<股票名称>",
  "ticker": "<ticker>",
  "market": "<A|US>",
  "start_date": "<起始年>-01-01",
  "sim_date": "<起始年>-01-01",
  "cash": 10000000,
  "positions": {},
  "current_node_index": 0,
  "status": "active"
}
```

### 第4步：备课（静默执行，不展示过程）

按 CLAUDE.md 中定义的备课流程执行。**整个备课过程不向用户展示任何中间输出**（API 调用、数据查询、节点设计等）。静默完成后直接进入第5步。

1. 知识打底（不输出）
2. 数据验证（不输出）
3. 教学设计（不输出）
4. 生成 `timeline.json` 写入 session 目录（不输出）

### 第5步：进入模拟

- 输出状态面板（见下方）
- 基于起始日期之前的公开信息，用中性语言向用户介绍这只股票的当前状况
- 不引用 timeline.json 中的任何内部字段（title、focus 等）
- 引导用户开始自由研究

---

## 恢复 Session 流程

1. 读取用户选中 session 的 `state.json`，恢复全部状态
2. 读取 `timeline.json`，加载节点列表
3. 根据 `current_node_index` 定位当前所在节点
4. 读取 `predictions.jsonl` 和 `actuals.jsonl`，了解用户历史预测与实际结果
5. 向用户回顾已完成的进度（只提及已揭晓的节点，不提及当前或未来节点的标题、日期、数量）
6. 输出状态面板
7. 基于当前 sim_date 用中性语言描述市场近况，进入导师模式

---

## 状态面板输出

进入模拟模式时（无论新建还是恢复），输出以下状态面板：

```
📍 投资训练模拟器已启动

- 股票：{stock}（{ticker}）
- 当前模拟日期：{sim_date}
- 训练进度：第 {current_node_index + 1} 节

你现在可以：
- 自由提问研究这只股票（我会基于模拟日期前的信息回答）
- 提交你的预测（业绩、股价、催化因素）
- 说"下一个"或"揭晓"推进到下一节点
- 说"暂停"保存进度退出
```

**状态面板安全规则：**
- 不展示节点标题（title 和 display_title 均不展示在面板中）
- 不展示训练阶段名称（改为编号"第 N 节"）
- 不展示剩余节点数量或总节点数

---

## 关键提醒

- 整个模拟过程 **严格遵守 CLAUDE.md 中的所有规则**，包括但不限于数据保护、增量保存、禁止覆盖结果文件等
- **信息隔离规则** 是模拟器的核心约束：所有回答、提示、数据查询必须严格限制在 `sim_date` 之前的信息，绝不能泄露未来信息
- **timeline.json 白名单规则**：仅 `date`、`type`、`display_title` 可展示给用户。`title`、`focus`、`common_mistakes`、`key_question`、`reveal_strategy` 及任何其他字段均为导师内部信息，严禁展示
- 所有数据查询（财报、新闻、股价等）**必须按 sim_date 过滤**，不得返回模拟日期之后的任何数据
- **备课过程静默执行**，不向用户展示任何中间输出
- **搜索新闻和研报时优先使用 Brave Search API**（支持日期过滤），设置 `freshness` 结束日期为 sim_date，从源头过滤未来信息
