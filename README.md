# GoodStar 命理 MCP：八字、紫微斗数、七政四余

简体中文｜[繁體中文](README.zh-TW.md)｜[English](README.en.md)

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/goodstar-app/chinese-astrology-mcp)

**GoodStar 让你的 AI 化身为命理专家**

GoodStar 命理 MCP 为 AI 工具提供八字、紫微斗数与七政四余排盘，并开放命理百科与古籍数表供其检索。AI 依出生日期、时间与地点取得命盘后，可引用古籍原文，就性格、事业、财运、婚姻等事项作出判断，并注明书名与卷次。

适用于 Claude、ChatGPT、WorkBuddy、Cherry Studio、TRAE、Cursor、Dify 等支持 MCP 的工具。

| 内容 | 说明 |
|---|---|
| 排盘 | 八字、紫微斗数、七政四余，依出生地真太阳时计算 |
| 命理百科 | 179 页，注明所据典籍，持续扩充中 |
| 古籍数表 | 328 项，收录神煞、星格、化曜等，逐项附原文与卷次 |
| 每周运势 | 按七政四余十二命宫撰写，每周一期 |

服务地址如下，免费使用，无须安装、登录或申请密钥：

```
https://goodstar.app/mcp
```

![GoodStar 七政四余命盘](assets/chart.png)

## 使用方式

| 使用方式 | 适用 |
|---|---|
| [仅连接 MCP](#连接方法) | 排盘、查阅古籍、查询每周运势 |
| [MCP 加 Skill](#skill)（推荐） | 另有分析步骤、古籍引用与复核的规范 |
| [直接使用网址](#不支持-mcp-时的使用方法) | 无法配置 MCP 的 AI |

连接 MCP 不会同时安装 Skill，须另行安装。

## 提问示例

以下出生资料为示例，使用时替换为实际资料。

1. 公历 1990 年 5 月 17 日 14:30，香港出生，女。请排八字命盘，引用古籍原文，判断格局、喜用神及适宜的职业。
2. 依同一出生资料排紫微斗数命盘，引用古籍原文，判断夫妻宫与财帛宫。
3. 依同一出生资料排七政四余命盘，引用古籍原文，判断命宫、夫妻宫与官禄宫的吉凶。
4. 分别依八字、紫微斗数、七政四余判断事业，并比较三者的异同。
5. 列出七政四余命盘中的神煞，逐项引用古籍原文，说明各主何事。
6. 排定七政四余命宫与命元星后，查询下周的命宫运势与命元星运势。
7. 引用古籍原文，说明紫炁为何星，并列出各书的异说。

AI 可检索的古籍原文，以七政四余夫妻宫为例：

> 妻妾一宫与命宫相对，又曰西没宫。看此宫有何星曜，若见金、木、水星，则主美貌，夫妇和睦。
>
> ——《星学大成》卷六「论妻妾宫」

## 回答示例

以下为 AI 依 Skill 的步骤回答第 1 题的节选。

**命盘**

| | 年柱 | 月柱 | 日柱 | 时柱 |
|---|---|---|---|---|
| 干支 | 庚午 | 辛巳 | 壬午 | 丁未 |
| 天干十神 | 偏印 | 正印 | 日主 | 正财 |

**古籍**

> 旺则宜泄宜伤，衰则喜帮喜助，子平之理也。
>
> ——《滴天髓》「衰旺」原注

> 若财多身弱，柱无印助，财少身强，柱有比劫，太过不及，皆不为福。
>
> ——《三命通会》卷六「论正财」

**推断**

- **格局**：巳月所藏的庚金透于年干，取偏印格。
- **强弱**：壬水生于巳月，失令，四支无根，所赖为庚、辛两印，属身弱。
- **喜用神**：以金为用神，以水为喜神，火、土偏重为忌。
- **职业**：印星两透，宜教育、研究、出版、文书、行政等重资历的工作。身弱而见正财，宜任职或与人合作，不宜独力举债创业。

## 连接方法

服务地址为 `https://goodstar.app/mcp`，传输方式为 Streamable HTTP，身份验证选择「无」。

### 网页及桌面应用

| 工具 | 添加位置 |
|---|---|
| Claude | [Connectors](https://claude.ai/customize/connectors) 页面，添加自定义连接器（custom connector） |
| ChatGPT | [Plugins](https://chatgpt.com/plugins) 页面，加号，**Add custom MCP server**，填写后选择 **Create as a plugin** |
| WorkBuddy | 左侧导航栏「连接器」，右上角「自定义连接器」 |
| Cherry Studio | 设置，MCP 服务器，添加，「从 JSON 导入」，或类型选择「可流式传输的 HTTP」 |
| Dify | 工具，MCP，添加 MCP 服务器（HTTP） |
| TRAE | MCP Servers 管理，添加，「手动添加」 |
| Qoder | 设置，MCP，My Servers，**+ Add** |
| Cursor | 编辑 `mcp.json` |
| Cline | 编辑 MCP 设置文件 |
| VS Code | 命令面板执行 **MCP: Add Server** |

### 命令行工具

```bash
# Claude Code
claude mcp add --transport http goodstar https://goodstar.app/mcp

# Codex
codex mcp add goodstar --url https://goodstar.app/mcp

# Gemini CLI
gemini mcp add --transport http goodstar https://goodstar.app/mcp

# Qwen Code
qwen mcp add --transport http goodstar https://goodstar.app/mcp

# Kimi CLI
kimi mcp add --transport http goodstar https://goodstar.app/mcp

# CodeBuddy Code
codebuddy mcp add --scope user --transport http goodstar https://goodstar.app/mcp
```

### JSON 配置

适用于 Cursor、TRAE、Qoder：

```json
{
  "mcpServers": {
    "goodstar": {
      "url": "https://goodstar.app/mcp"
    }
  }
}
```

适用于 WorkBuddy、CodeBuddy，须写明 `type`：

```json
{
  "mcpServers": {
    "goodstar": {
      "type": "http",
      "url": "https://goodstar.app/mcp"
    }
  }
}
```

适用于 Cherry Studio、Cline：

```json
{
  "mcpServers": {
    "goodstar": {
      "type": "streamableHttp",
      "url": "https://goodstar.app/mcp"
    }
  }
}
```

其他支持 Streamable HTTP 的 MCP 客户端，亦可使用上述地址。

## Skill

[`chinese-astrology`](skills/chinese-astrology/SKILL.md) 为配套的 Agent Skill，规定 AI 排盘、查阅古籍与作答的步骤，并要求将命盘数据、古籍原文、释义与推断分别列出。适用于 Claude Code、Codex、Cursor 等支持 Agent Skills 的工具。

```bash
npx skills add goodstar-app/chinese-astrology-mcp
```

## 不支持 MCP 时的使用方法

网页版 AI 未提供 MCP 设置，但能够打开网址的，可使用排盘接口，无须安装、登录或密钥。复制以下文字，替换出生资料后发送：

```text
请打开以下网址取得命盘：
https://goodstar.app/api/v1/chart?date=1990-05-17&time=14:30&gender=female&place=Hong+Kong

再从命理百科目录中选读相关文章：
https://goodstar.app/zh-CN/wiki.md

引用古籍原文，判断性格、事业与婚姻，并注明书名与卷次。
```

| 用途 | 网址 |
|---|---|
| 三种命盘的数据（JSON） | `https://goodstar.app/api/v1/chart?出生资料` |
| 七政四余盘图（PNG） | `https://goodstar.app/api/v1/plate.png?出生资料` |
| 搜索命理百科与古籍数表 | `https://goodstar.app/.well-known/search?q=搜索文字&lang=zh-CN` |
| 读取文章全文（Markdown） | 网页地址后加 `.md`，例如 `https://goodstar.app/zh-CN/qizheng/houses/spouse.md` |

同一网络每日最多调用 5000 次，全部参数见[接口说明](https://goodstar.app/zh-CN/chart-api?utm_source=github)。

## 排盘内容

| 命盘 | 返回内容 |
|---|---|
| 八字 | 四柱干支、日主、十神、藏干、纳音、十二长生、大运 |
| 紫微斗数 | 十二宫、主星与辅星、庙旺、生年四化、大限、命主、身主、五行局 |
| 七政四余 | 命度、身度、命主、十一曜的宫位与宿度、留伏迟速、强弱、庙旺、化曜、神煞、十二宫、守照，另附盘图 |

- 命盘由排盘程序计算，AI 不参与推算。日、月、五星的位置依星历计算。
- 出生时间依出生地的经纬度、当年时区与夏令时，换算为真太阳时。
- 七政四余以《郑氏星案》所载四十张元代星盘校验，命宫全部相符，三十九张的命度相差不足两度，数据见 [qizheng-data](https://github.com/goodstar-app/qizheng-data)。
- 盘制、命宫起法、夜子时、起运等设置均可指定，参数见[接口说明](https://goodstar.app/zh-CN/chart-api?utm_source=github)。

## 命理百科

[命理百科](https://goodstar.app/wiki?utm_source=github)的文章注明所据典籍，各书说法不同的一并列出。百科持续扩充中，新增内容无须更新即可查阅。

| 栏目 | 内容 |
|---|---|
| 八字 | 五行、天干地支、合冲刑害、神煞、格局、喜用神、十神、大运与流年，事业、财运、婚姻、合婚、子女、学业 |
| 紫微斗数 | 十四主星、四化、十二宫、格局、派别、大限与流年、合盘，夫妻、官禄、财帛各宫 |
| 七政四余 | 源流、典籍、解盘步骤、用语，十一曜，二十八宿，十二宫，命度、身宫、大限、小限、流年、用恩仇难、化曜等排盘方法，古籍数表，每周运势 |
| 大六壬 | 起课之法、九宗门、十二天将、占例、术语 |
| 2027 丁未年 | 十二生肖运程、犯太岁生肖、化解与禁忌 |

主要引用的典籍：《星学大成》《张果星宗》《郑氏星案》《三命通会》《渊海子平》《子平真诠》《滴天髓》《紫微斗数全书》《六壬大全》。

## 古籍数表

依《张果星宗》《星学大成》整理，每项列出取值、原文、卷次、篇名与维基文库网址。

| 数表 | 项数 | 内容 |
|---|---|---|
| 星格 | 151 | 七政入垣、五星随月等格局 |
| 神煞 | 106 | 文昌等神煞的起法与取值 |
| 化曜 | 47 | 十干化曜、十神化曜等 |
| 用恩仇难 | 14 | 各星的用、恩、仇、难 |
| 庙旺 | 6 | 垣、庙、旺、乐、喜、怒 |
| 大限 | 4 | 各宫大限的年数与限度 |

## 每周运势

[每周运势](https://goodstar.app/qizheng/weekly?utm_source=github)每周一期，按七政四余十二命宫写工作、财运、感情、健康与须留意之事，并列出所据的天象。AI 排定命宫与命元星后，可以 `weekly_fortune` 查询本周或下周的内容，尚未发布的一周返回未发布。

每期分为两种：

- **命宫运势**：按十二命宫写，文中所称命主即命宫主，为命宫所在之支的主星。
- **命元星运势**：按命元星写，昼生取命度所在宿的主星，夜生取身度所在宿的主星。

RSS 订阅：[每周运势](https://goodstar.app/zh-CN/qizheng/weekly/feed.xml)、[最新文章](https://goodstar.app/zh-CN/feed.xml)。

## 工具

| 名称 | 用途 |
|---|---|
| `qizheng_chart` | 七政四余排盘 |
| `bazi_chart` | 八字排盘 |
| `ziwei_chart` | 紫微斗数排盘 |
| `weekly_fortune` | 依周次取每周运势 |
| `search` | 搜索命理百科与古籍数表 |
| `fetch` | 读取全文 |

六个工具均为只读。排盘须提供公历出生日期、时间与性别。大六壬只提供文章，不提供排盘。

## GoodStar GS-1

[GS-1](https://goodstar.app/gs-1?utm_source=github) 是 GoodStar 研发的专业七政四余命理 AI，融合果老、琴堂两派理论，兼采尽三断法，用于撰写年运与终身命书，并依同一张命盘回答追问。

GS-1 在 [GoodStar 网站](https://goodstar.app/?utm_source=github)提供，不包含在本 MCP 之内，经 MCP 取得的命盘，由所用的 AI 解读。

## 使用说明

- 同一网络每日最多调用 5000 次。
- 工具不接受姓名，出生资料不写入服务器日志。打开返回结果中的 `links.page` 时，GoodStar 网站会保存该命盘以供显示。
- 工具只返回命盘数据与资料，解读由所用的 AI 撰写，仅供参考。
- 数据、文章与盘图的引用条件见[引用与版权](https://goodstar.app/zh-CN/citation?utm_source=github)。

## 许可

说明、连接配置与 Skill 采用 [MIT 许可](LICENSE)。排盘服务、命理百科、古籍数表与盘图不在此列，引用条件见[引用与版权](https://goodstar.app/zh-CN/citation?utm_source=github)。

## 联系方式

问题与勘误请提交至 GitHub Issues，或致信 support@goodstar.app 。

本服务由 [GoodStar](https://goodstar.app/?utm_source=github) 提供。网站另设[七政四余](https://goodstar.app/?utm_source=github)、[八字](https://goodstar.app/bazi-chart?utm_source=github)及[紫微斗数](https://goodstar.app/ziwei-chart?utm_source=github)免费排盘。
