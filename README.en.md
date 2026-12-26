# GoodStar MCP: BaZi, Zi Wei Dou Shu and Qi Zheng Si Yu

[简体中文](README.md)｜[繁體中文](README.zh-TW.md)｜English

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/goodstar-app/chinese-astrology-mcp)

**GoodStar turns your AI into an expert in Chinese astrology**

GoodStar MCP provides AI tools with chart calculation for BaZi (Four Pillars of Destiny), Zi Wei Dou Shu (Purple Star Astrology) and Qi Zheng Si Yu (Seven Governors and Four Remainders), together with a searchable encyclopedia and tables of classical rules. Given a birth date, time and place, the AI obtains the chart and can assess character, career, wealth and marriage with quotations from the classical texts, citing book and volume.

It works with Claude, ChatGPT, WorkBuddy, Cherry Studio, TRAE, Cursor, Dify and other tools that support MCP.

| Contents | Description |
|---|---|
| Charts | BaZi, Zi Wei Dou Shu and Qi Zheng Si Yu, calculated in true solar time for the birthplace |
| Encyclopedia | 179 pages that name their sources, with more being added |
| Classical tables | 328 entries on shensha, star patterns, transformations and more, each with the original text and volume |
| Weekly forecast | Published weekly for the twelve Qi Zheng Si Yu life palaces |

The service is free and requires no installation, login or API key:

```
https://goodstar.app/mcp
```

![A Qi Zheng Si Yu chart by GoodStar](assets/chart.png)

## Ways to use it

| Option | Suitable for |
|---|---|
| [MCP only](#connecting) | Casting charts, consulting the classical texts, weekly forecasts |
| [MCP and Skill](#skill) (recommended) | The above, with rules for analysis, quotation and checking |
| [URLs](#without-mcp) | AI tools that cannot be configured with MCP |

Connecting the MCP server does not install the Skill. Install it separately.

## Example prompts

The birth details below are examples. Replace them with actual details.

1. Female, born in Hong Kong on 17 May 1990 at 14:30. Cast a BaZi chart, quote the classical texts, and assess its structure, favourable elements and suitable occupations.
2. Cast a Zi Wei Dou Shu chart for the same birth, quote the classical texts, and assess the marriage and wealth palaces.
3. Cast a Qi Zheng Si Yu chart for the same birth, quote the classical texts, and assess the life, marriage and career palaces.
4. Assess career by BaZi, Zi Wei Dou Shu and Qi Zheng Si Yu, and compare the three.
5. List the shensha in the Qi Zheng Si Yu chart, quoting the source and meaning of each.
6. Determine the Qi Zheng Si Yu life palace and the origin star, then look up next week's forecast for both.
7. Explain Zi Qi (紫炁) with quotations from the classical texts, and list the differing accounts.

A passage available to the AI, on the marriage palace in Qi Zheng Si Yu:

> 妻妾一宫与命宫相对，又曰西没宫。看此宫有何星曜，若见金、木、水星，则主美貌，夫妇和睦。
>
> The palace of wives stands opposite the life palace and is also called the setting palace. See which stars occupy it: with Venus, Jupiter or Mercury, the spouse is handsome and the couple live in harmony.
>
> *Xing Xue Da Cheng* (《星學大成》), volume 6

## Example answer

An excerpt from an AI answer to prompt 1, following the steps in the Skill, translated from Chinese.

**Chart**

| | Year | Month | Day | Hour |
|---|---|---|---|---|
| Pillar | 庚午 | 辛巳 | 壬午 | 丁未 |
| Ten god of the stem | Indirect Resource | Direct Resource | Day Master | Direct Wealth |

**Classical texts**

> 旺则宜泄宜伤，衰则喜帮喜助，子平之理也。
>
> A strong Day Master should be drained and spent; a weak one welcomes support and aid. Such is the principle of Zi Ping.
>
> *Di Tian Sui* (《滴天髓》), original note on strength and weakness

> 若财多身弱，柱无印助，财少身强，柱有比劫，太过不及，皆不为福。
>
> Much wealth with a weak Day Master and no Resource to help, or little wealth with a strong Day Master and rival stars present: excess and deficiency alike bring no fortune.
>
> *San Ming Tong Hui* (《三命通會》), volume 6, on Direct Wealth

**Inference**

- **Structure**: the metal stem 庚 hidden in the month branch 巳 appears in the year stem, giving an Indirect Resource structure.
- **Strength**: the water Day Master 壬 is born in a fire month and has no root in the four branches. It relies on the two Resource stems 庚 and 辛, and is weak.
- **Favourable elements**: metal first, then water. Fire and earth are already heavy and unfavourable.
- **Occupations**: with both Resource stars visible, work that rests on qualifications suits, such as teaching, research, publishing and administration. With a weak Day Master and visible wealth, employment or partnership is preferable to borrowing alone to start a business.

## Connecting

The server URL is `https://goodstar.app/mcp`. The transport is Streamable HTTP, and no authentication is required.

### Web and desktop applications

| Tool | Where to add the server |
|---|---|
| Claude | [Connectors](https://claude.ai/customize/connectors) page, add a custom connector |
| ChatGPT | [Plugins](https://chatgpt.com/plugins) page, plus button, **Add custom MCP server**, then **Create as a plugin** |
| WorkBuddy | Connectors in the left sidebar, then custom connector at the top right |
| Cherry Studio | Settings, MCP servers, add, import from JSON, or choose the `streamableHttp` type |
| Dify | Tools, MCP, add an MCP server (HTTP) |
| TRAE | MCP Servers management, add manually |
| Qoder | Settings, MCP, My Servers, **+ Add** |
| Cursor | Edit `mcp.json` |
| Cline | Edit the MCP settings file |
| VS Code | Run **MCP: Add Server** from the Command Palette |

### Command-line tools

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

### JSON configuration

For Cursor, TRAE and Qoder:

```json
{
  "mcpServers": {
    "goodstar": {
      "url": "https://goodstar.app/mcp"
    }
  }
}
```

For WorkBuddy and CodeBuddy, which need `type`:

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

For Cherry Studio and Cline:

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

Other MCP clients that support Streamable HTTP can use the same URL.

## Skill

[`chinese-astrology`](skills/chinese-astrology/SKILL.md) is a companion Agent Skill. It sets out how the AI should cast charts, consult the classical texts and answer, and requires chart data, quotations, explanations and inferences to be listed separately. It works with Claude Code, Codex, Cursor and other tools that support Agent Skills.

```bash
npx skills add goodstar-app/chinese-astrology-mcp
```

## Without MCP

Web versions of AI tools that offer no MCP settings but can open a URL may use the chart API instead. It needs no installation, login or key. Copy the text below, replace the birth details and send it:

```text
Open this URL to get the birth chart:
https://goodstar.app/api/v1/chart?date=1990-05-17&time=14:30&gender=female&place=Hong+Kong

Then choose the relevant articles from this encyclopedia index (in Chinese):
https://goodstar.app/zh-TW/wiki.md

Assess character, career and marriage with quotations from the classical texts, citing book and volume.
```

| Purpose | URL |
|---|---|
| Data for all three charts (JSON) | `https://goodstar.app/api/v1/chart?BIRTH_DETAILS` |
| Qi Zheng Si Yu chart image (PNG) | `https://goodstar.app/api/v1/plate.png?BIRTH_DETAILS` |
| Search the encyclopedia and classical tables, in Chinese | `https://goodstar.app/.well-known/search?q=TEXT&lang=zh-TW` |
| Full text of an article (Markdown) | Add `.md` to a page address, such as `https://goodstar.app/zh-TW/qizheng/houses/spouse.md` |

Up to 5,000 calls per day from one network. All parameters are listed in the [API reference](https://goodstar.app/zh-TW/chart-api?utm_source=github) (in Chinese).

## Charts

| Chart | Contents |
|---|---|
| BaZi | Four pillars, day master, ten gods, hidden stems, nayin, twelve growth stages, ten-year luck cycles |
| Zi Wei Dou Shu | Twelve palaces, major and minor stars, brightness, birth-year transformations, ten-year limits, soul and body masters, five-element class |
| Qi Zheng Si Yu | Life and body degrees, lord of life, palace and lunar mansion of eleven luminaries, motion, strength, dignities, transformations, shensha, twelve palaces, aspects, and a chart image |

- Charts are computed by a program, not worked out by the AI. Positions of the Sun, Moon and five planets come from an ephemeris.
- Birth times are converted to true solar time from the coordinates, historical time zone and daylight saving rules of the birthplace.
- The Qi Zheng Si Yu calculation was checked against the forty Yuan-dynasty charts in *Zheng's Star Cases* (《鄭氏星案》). The life palace matches in all forty, and the life degree is within two degrees in thirty-nine. See [qizheng-data](https://github.com/goodstar-app/qizheng-data).
- Chart system, life palace method, late-zi-hour rule and other settings can be specified.

## Encyclopedia

Articles in the [encyclopedia](https://goodstar.app/wiki?utm_source=github) name the classical texts they rely on and list differing accounts side by side. The encyclopedia is still growing, and new pages need no update on your side.

| Section | Contents |
|---|---|
| BaZi | Five elements, stems and branches, combinations and clashes, shensha, structures, favourable elements, ten gods, luck cycles, career, wealth, marriage, children, study |
| Zi Wei Dou Shu | Fourteen major stars, four transformations, twelve palaces, patterns, schools, ten-year and annual limits, compatibility |
| Qi Zheng Si Yu | History, books, how to read a chart, glossary, eleven luminaries, 28 lunar mansions, twelve palaces, charting methods, classical tables, weekly forecasts |
| Da Liu Ren | Casting method, nine methods, twelve generals, worked examples, glossary |
| 2027, year of the Goat | Forecasts for the twelve animal signs, Tai Sui |

Main sources: 《星學大成》《張果星宗》《鄭氏星案》《三命通會》《淵海子平》《子平真詮》《滴天髓》《紫微斗數全書》《六壬大全》.

## Tables of classical rules

Compiled from *Zhang Guo Xing Zong* (《張果星宗》) and *Xing Xue Da Cheng* (《星學大成》). Each entry gives the values, the original text, volume, chapter and a Wikisource link.

| Table | Entries |
|---|---|
| Star patterns (星格) | 151 |
| Shensha (神煞) | 106 |
| Transformed stars (化曜) | 47 |
| Helpers and adversaries (用恩仇難) | 14 |
| Dignities (廟旺) | 6 |
| Major limits (大限) | 4 |

## Weekly forecast

The [weekly forecast](https://goodstar.app/qizheng/weekly?utm_source=github) covers work, money, love, health and points to watch for each of the twelve Qi Zheng Si Yu life palaces, and lists the planetary events behind it. After casting a chart, the AI can look up this week or next week with `weekly_fortune`, which reports when a week has not been published.

Each issue has two parts:

- **By life palace**, for the twelve palaces. The lord mentioned in the text is the life palace lord (命宮主), the ruler of the branch where the life palace falls.
- **By origin star** (命元星): the ruler of the mansion holding the life degree for daytime births, or the body degree for night-time births.

RSS, in Chinese: [weekly forecast](https://goodstar.app/zh-CN/qizheng/weekly/feed.xml), [new articles](https://goodstar.app/zh-CN/feed.xml).

## Tools

| Name | Purpose |
|---|---|
| `qizheng_chart` | Cast a Qi Zheng Si Yu chart |
| `bazi_chart` | Cast a BaZi chart |
| `ziwei_chart` | Cast a Zi Wei Dou Shu chart |
| `weekly_fortune` | Get the weekly forecast for a given week |
| `search` | Search the encyclopedia and classical tables |
| `fetch` | Read the full text of a page |

All six tools are read-only. A chart needs a Gregorian birth date, a time and a gender. Da Liu Ren is covered by articles only. Results and articles are in Chinese, which the AI can translate. Searches should be in Chinese.

## GoodStar GS-1

[GS-1](https://goodstar.app/gs-1?utm_source=github) (page in Chinese) is GoodStar's specialist AI for Qi Zheng Si Yu. It combines the Guo Lao (果老) and Qin Tang (琴堂) schools with the Jin San (盡三) method of judgement. It writes yearly forecasts and life readings, and answers follow-up questions on the same chart.

GS-1 is available on the [GoodStar website](https://goodstar.app/?utm_source=github) and is not part of this MCP server. Charts obtained through MCP are interpreted by the AI you use.

## Limits

- Up to 5,000 calls per day from one network.
- The tools do not accept names, and birth data is not written to server logs. Opening `links.page` from a result saves that chart on the GoodStar website so that it can be displayed.
- The tools return chart data and reference texts. Interpretations are written by the AI you use and are for reference only.
- Terms for quoting data, articles and chart images are on the [citation page](https://goodstar.app/zh-CN/citation?utm_source=github) (in Chinese).

## Licence

The documentation, connection settings and Skill are under the [MIT License](LICENSE). The chart service, encyclopedia, classical tables and chart images are not covered; see the [citation page](https://goodstar.app/zh-CN/citation?utm_source=github) (in Chinese).

## Contact

Open a GitHub issue or write to support@goodstar.app.

Provided by [GoodStar](https://goodstar.app/?utm_source=github).
