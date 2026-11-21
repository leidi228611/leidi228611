# 你好，我是磊少 👋

> 把想法做成能跑的东西 —— **[aileishao.com](https://aileishao.com)**

我做三件事：**股鉴（A 股模拟交易实验）**、**AI 本地服务商（本地大模型/私有知识库）**、**AI 获客系统（婚纱礼服馆案例）**。

## 🔭 正在做

| 项目 | 说明 | 入口 |
|---|---|---|
| **股鉴** | A 股模拟交易实验：真实行情、每日买卖、滑点与盈亏留痕，验证「规则到底有没有 edge」 | [aileishao.com/gujian](https://aileishao.com/gujian/) |
| **AI 本地服务商** | 把大模型、知识库、自动化留在自己的电脑上：本地部署、数据不出内网、私有知识库 | [aileishao.com](https://aileishao.com) |
| **AI 获客系统** | 婚纱礼服馆案例：线索采集 → AI 意向分析 → 小红书托管 → 图片工坊（[在线演示](https://aileishao.com/demo/)） | [aileishao.com](https://aileishao.com) |

## 🛠 开源项目

### [gujian-data](https://github.com/leidi228611/gujian-data)

> 股鉴数据工具集：A 股实时行情多源容错（东财 / 腾讯 / 同花顺 / 新浪）+ 通达信本地日线解析

- 多源自动切换、失败源冷却，买入/卖出独立源顺序
- `.day` 32 字节解析、复权、指数、全市场健康检查
- 纯 Python（标准库 + numpy），`pip install -e .` 即用

```python
from gujian_data.config import Config
from gujian_data.datasource import DataHub, normalize

hub = DataHub(Config())
print(hub.quote(normalize("600519")))
```

## 🧭 技术栈

`Python` · `数据采集与容错` · `通达信本地数据` · `多因子/回测` · `本地大模型部署` · `FastAPI` · `Nginx/云服务器` · `企业微信集成`

## 📫 找我

- 站点：<https://aileishao.com>
- 邮箱：<mailto:61246225@qq.com>

> 本站与仓库内容仅为个人实验记录，不构成任何投资建议；市场有风险，决策需谨慎。
