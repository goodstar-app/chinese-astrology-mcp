---
name: chinese-astrology
description: 八字、紫微斗数、七政四余排盘与解读，引用古籍原文并注明书名与卷次。用户提供出生日期询问性格、事业、财运、婚姻、大运流年，或询问命理术语、每周运势时使用。Casts and interprets BaZi (Four Pillars), Zi Wei Dou Shu (Purple Star) and Qi Zheng Si Yu charts with quotations from the classical texts. Use when the user gives birth details and asks about character, career, wealth, marriage or luck cycles, or asks about Chinese astrology terms or the weekly forecast.
compatibility: 需要连接 GoodStar MCP（https://goodstar.app/mcp），或能够打开网址。Requires the GoodStar MCP server or web access.
metadata:
  author: GoodStar
  version: "1.2.0"
---

# 命理排盘与解读

以 GoodStar 的排盘程序取得命盘，以命理百科与古籍数表查得依据，再作判断。命盘一律由程序排定，不自行推算干支与星曜位置。以用户所用的语言回答，古籍原文保留中文。

## 取得资料

已连接 GoodStar MCP 的，使用下列工具：

| 工具 | 用途 |
|---|---|
| `bazi_chart` | 八字排盘 |
| `ziwei_chart` | 紫微斗数排盘 |
| `qizheng_chart` | 七政四余排盘 |
| `weekly_fortune` | 依周次取每周运势 |
| `search` | 搜索命理百科与古籍数表，以中文词搜索 |
| `fetch` | 读取一页全文 |

未连接的，改用网址：

- 排盘：`https://goodstar.app/api/v1/chart?date=YYYY-MM-DD&time=HH:MM&gender=male 或 female&place=出生地`，一次返回三种命盘
- 搜索：`https://goodstar.app/.well-known/search?q=中文词&lang=zh-CN`
- 全文：`https://goodstar.app/zh-CN` 加下文所列路径，再加 `.md`

无法自行打开网址的，将填好的排盘网址交给用户，请用户贴回对话或复制其内容。

## 步骤

1. **确认出生资料。** 须有公历出生日期、时间与性别，缺一项即先询问。用户给农历日期的，先问明公历日期。没有出生地的，说明将不换算真太阳时。
2. **排盘。** 用户指定一种的，只排这一种。未指定的，三种都排。
3. **核对。** 列出返回的地点、时区与真太阳时（`input.trueSolarDateTime`），地点不符的，改用经纬度重排。
4. **查依据。** 按下表读取相关页面，再以盘中实际出现的星曜、十神、宫位名称搜索。结果的「匹配」一项为部分或相近的，或返回说明写有未收录的词的，须读过全文，确认所论为同一事，方可引用。
5. **判断。** 逐条由盘中事实与古籍依据推出，两者缺一的不作判断。
6. **复核。** 逐条核对盘中数据与引文，与返回结果不符的删去。

## 查阅的页面

| 事项 | 八字 | 紫微斗数 | 七政四余 |
|---|---|---|---|
| 解读次序 | `/bazi/geju`、`/bazi/xiyongshen` | `/ziwei/chart`、`/ziwei/stars` | `/qizheng/how-to-read`、`/qizheng/lords` |
| 性格 | `/bazi/ten-gods` | `/ziwei/palaces` | `/qizheng/houses/life` |
| 事业 | `/bazi/career` | `/ziwei/career-palace` | `/qizheng/houses/career` |
| 财运 | `/bazi/wealth` | `/ziwei/wealth-palace` | `/qizheng/houses/wealth` |
| 婚姻 | `/bazi/marriage` | `/ziwei/spouse-palace` | `/qizheng/houses/spouse` |
| 子女 | `/bazi/children` | `/ziwei/palaces` | `/qizheng/houses/children` |
| 运限 | `/bazi/dayun-liunian` | `/ziwei/limits`、`/ziwei/liunian` | `/qizheng/methods/major-limits`、`/qizheng/methods/year-limits` |

以 `fetch` 读取时，路径前加 `/zh-CN`。

## 命宫主与命元星

- **命宫主**：命宫所在之支的主星，取 `palaces[]` 中 `house` 为命宫的一项的 `ruler`。
- **命元星**：昼生取命度所在宿的主星，夜生取身度所在宿的主星，取 `origin`。
- **`lifeLord`**：排盘程序论命所取的主星，默认取命元星。
- 两者常为不同的星。回答时分别称为命宫主与命元星，不单写「命主」，并向用户说明两者的含义。

## 引用古籍

- 只引用 `search`、`fetch` 或上述网址返回的原文，不凭记忆引用。
- 注明书名、卷次与篇名，附返回结果中的网址。
- 原文所论对象与命主不同的，例如原文论男命而命主为女，须写明。
- 各书说法不同的，一并列出。
- 未查得原文的，写明未查得。

## 回答的写法

分为四类，逐类标明，不相混：

1. **命盘**：程序返回的数据
2. **古籍**：原文与出处
3. **释义**：原文的白话意思
4. **推断**：结合命盘得出的判断，写明依据哪一条命盘与哪一条原文

三种命盘结论不同的，分别列出，不强求一致。

## 每周运势

每周运势分为两种：命宫运势按十二命宫写，文中所称命主即命宫主；命元星运势按命元星写。两种都要给出，分别标明。

1. 以 `qizheng_chart` 取得命宫地支 `life.palace` 与命元星 `origin`。命宫并非生日星座。
2. 以 `weekly_fortune` 查询，`week` 为 0 即本周，1 即下周，`palace` 填命宫地支，`star` 填命元星。
3. 回答时写明起止日期。`published` 为 `false` 的，告知该周尚无内容，不以其他日期的内容代替。

未连接 MCP 的，读取 `/qizheng/weekly`，按起止日期选取。

## 不作的判断

- 不断言死亡、疾病诊断、离婚、破产等必然发生的结果。
- 涉及医疗、法律、投资的，说明应咨询专业人士。
- 说明命理属传统文化，内容仅供参考。
