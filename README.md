# 投资训练模拟器

LLM 驱动的投资训练沙盒。Claude 扮演全知导师，带你在时间压缩的历史市场中训练投资判断力——业绩预测、股价预测、催化因素识别。

## 怎么用

在 Claude Code 里打开这个项目目录，说"模拟茅台从2021年开始"或任何你想练的股票+年份，Claude 会自动进入导师模式。

## 前置条件

### 必须

1. **Claude Code** — 在这个目录下打开
2. **妙想 Skill（mx-finance 系列）** — A股数据的主力工具，需要已安装以下 skill：
   - `mx-finance-data`（财务数据查询）
   - `mx-macro-data`（宏观数据）
   - `mx-financial-assistant`（金融问答）
   - `mx-finance-search`（资讯搜索）
3. **Brave Search API Key** — 搜索新闻/研报时做日期过滤，[免费申请](https://brave.com/search/api/)

### 可选（美股需要）

4. **yfinance** — `pip install yfinance`，美股行情，免费无需 key
5. **FMP API Key** — 美股财报，[免费注册](https://site.financialmodelingprep.com/register)
6. **FRED API Key** — 美国宏观数据，[免费申请](https://fred.stlouisfed.org/docs/api/api_key.html)
7. **SEC EDGAR Skill** — 美股财报原文
8. **Tushare Token** — A股数据兜底，[免费注册](https://tushare.pro/register)

### 配置

```bash
cp .env.example .env
# 编辑 .env，填入你的 API keys
```

## 核心文件

| 文件 | 作用 |
|------|------|
| `CLAUDE.md` | 导师协议：角色定义、信息隔离规则、数据工具指南、教学方法论 |
| `skills/sim.md` | `/sim` 入口技能：session 创建/恢复、状态面板 |
| `.env` | API Keys（不提交） |
| `sessions/` | 训练记录（自动生成） |

## 支持的市场

- **A股**：大票为主（数据源：妙想 + Tushare 兜底）
- **美股**：优先大票（数据源：yfinance + FMP + SEC EDGAR）

## 注意

- 妙想 skill 的脚本路径在 CLAUDE.md 中用 `~/skills/` 表示，如果你的妙想安装在其他位置，需要修改 CLAUDE.md 中的路径
- Brave Search API 免费 tier 每月 2000 次查询，正常训练够用
