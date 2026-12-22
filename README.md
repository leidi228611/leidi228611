# 你好，我是磊少 👋

> 把想法做成能跑的东西 —— **[aileishao.com](https://aileishao.com/?from=github)**

> 🆕 最近开源了 **[gujian-data](https://github.com/leidi228611/gujian-data)**：A 股多源实时行情容错 + 通达信本地日线解析，MIT；不用从零接行情源。
>
> 🧭 **2026-12-22 更新**：股鉴模拟盘规则页、FAQ、V5页已按当前 A/B/C/D 规则校准 → **[看当前规则](https://aileishao.com/qa/gujian-rules.html?from=github)**

我做三件事：**股鉴实验室（A 股模拟交易实验）**、**AI 本地服务商（本地大模型/私有知识库）**、**AI 获客系统（婚纱礼服馆案例）**。

## 🔭 最近在做什么

| 项目 | 说明 | 入口 |
|---|---|---|
| **股鉴实验室** | A 股模拟交易实验：真实行情、固定规则、每天自动买卖、滑点与盈亏留痕，用来验证「规则到底有没有 edge」 | [aileishao.com/gujian](https://aileishao.com/gujian/?from=github) |
| **股鉴实验室数据工具** | 从股鉴实验室抽出的 A 股数据基础设施：多源实时行情容错 + 通达信本地日线解析，MIT 开源 | [gujian-data](https://github.com/leidi228611/gujian-data) |
| **AI 本地服务商** | 把大模型、知识库、自动化留在自己的电脑上：本地部署、数据不出内网 | [服务页](https://aileishao.com/services.html?from=github) |
| **AI 获客系统** | 婚纱礼服馆案例：线索采集 → AI 意向分析 → 内容生产 → H5 预约 → 企业微信通知 | [aileishao.com](https://aileishao.com/?from=github) |
| **问答库** | AI 本地部署成本、私有知识库选型、股鉴实验室规则、低价股回测的简明结论 | [aileishao.com/qa](https://aileishao.com/qa/?from=github) |

## 📚 专题与最新指南

- **[AI 本地部署与本地模型](https://aileishao.com/local-ai/?from=github)**：显卡、成本、私有知识库怎么选
- **[A股模拟交易实验](https://aileishao.com/stock-lab/?from=github)**：规则、公开账本与回测
- [本地模型怎么选：7B、14B、32B 分别适合什么场景？](https://aileishao.com/writing/local-model-sizes-2026.html?from=github)
- [低价股回测为什么容易高估收益？四个偏差，用公开数字对照](https://aileishao.com/writing/low-price-backtest-biases-2026.html?from=github)

## 🧪 股鉴实验室现在有什么

- **真实行情**：多源实时行情容错（东财/腾讯/同花顺/新浪）
- **固定规则（2026-12-22 更新）**：A 为 T+8、8 个槽位；B 为 T+11、11 个槽位并加 20 日均振幅≥2.5% 过滤；A/B 单笔≤5,000、每天最多买 1 只。C 为 T+1、1 槽、4,000 元本金，当前暂停新买入；D 为 5 元内、+5% 卖出、最长 40 个交易日的研究臂
- **全程留痕**：成交价、滑点、费用、盈亏、持仓到期日
- **公开可查**：[股鉴实验室大屏](https://aileishao.com/gujian/?from=github) · [规则说明](https://aileishao.com/qa/gujian-rules.html?from=github)
- **五元股实验**：269,972 个样本 + 50 个随机种子回测，结果公开
- **低价股回测结论**：[5/10/20 元池到底有没有 edge](https://aileishao.com/qa/gujian-edge.html?from=github)

## 🛠 开源项目

### [gujian-data](https://github.com/leidi228611/gujian-data)

> A 股实时行情多源容错 + 通达信本地日线解析

- 多源自动切换、失败源冷却，买入/卖出独立源顺序
- `.day` 32 字节解析、复权、指数、全市场健康检查
- 纯 Python（标准库 + numpy），`pip install -e .` 即用

## 🧭 技术栈

`Python` · `数据采集与容错` · `通达信本地数据` · `多因子/回测` · `本地大模型部署` · `FastAPI` · `Nginx/云服务器` · `企业微信集成`

## 📫 找我

- 站点：<https://aileishao.com/?from=github>
- 关于：<https://aileishao.com/about.html?from=github>
- 问答库：<https://aileishao.com/qa/?from=github>
- 邮箱：<mailto:61246225@qq.com>

> 本站与仓库内容仅为个人实验记录，不构成任何投资建议；市场有风险，决策需谨慎。
