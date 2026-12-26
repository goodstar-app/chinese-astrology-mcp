# GoodStar 命理 MCP：八字、紫微斗數、七政四餘

[简体中文](README.md)｜繁體中文｜[English](README.en.md)

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/goodstar-app/chinese-astrology-mcp)

**GoodStar 讓你的 AI 化身為命理專家**

GoodStar 命理 MCP 為 AI 工具提供八字、紫微斗數與七政四餘排盤，並開放命理百科與古籍數表供其檢索。AI 依出生日期、時間與地點取得命盤後，可引用古籍原文，就性格、事業、財運、婚姻等事項作出判斷，並註明書名與卷次。

適用於 Claude、ChatGPT、WorkBuddy、Cherry Studio、TRAE、Cursor、Dify 等支援 MCP 的工具。

| 內容 | 說明 |
|---|---|
| 排盤 | 八字、紫微斗數、七政四餘，依出生地真太陽時計算 |
| 命理百科 | 179 頁，註明所據典籍，持續擴充中 |
| 古籍數表 | 328 項，收錄神煞、星格、化曜等，逐項附原文與卷次 |
| 每週運勢 | 按七政四餘十二命宮撰寫，每週一期 |

服務網址如下，免費使用，無須安裝、登入或申請金鑰：

```
https://goodstar.app/mcp
```

![GoodStar 七政四餘命盤](assets/chart.png)

## 使用方式

| 使用方式 | 適用 |
|---|---|
| [僅連接 MCP](#連接方法) | 排盤、查閱古籍、查詢每週運勢 |
| [MCP 加 Skill](#skill)（推薦） | 另有分析步驟、古籍引用與複核的規範 |
| [直接使用網址](#不支援-mcp-時的使用方法) | 無法設定 MCP 的 AI |

連接 MCP 不會同時安裝 Skill，須另行安裝。

## 提問範例

以下出生資料為範例，使用時替換為實際資料。

1. 公曆 1990 年 5 月 17 日 14:30，香港出生，女。請排八字命盤，引用古籍原文，判斷格局、喜用神及適宜的職業。
2. 依同一出生資料排紫微斗數命盤，引用古籍原文，判斷夫妻宮與財帛宮。
3. 依同一出生資料排七政四餘命盤，引用古籍原文，判斷命宮、夫妻宮與官祿宮的吉凶。
4. 分別依八字、紫微斗數、七政四餘判斷事業，並比較三者的異同。
5. 列出七政四餘命盤中的神煞，逐項引用古籍原文，說明各主何事。
6. 排定七政四餘命宮與命元星後，查詢下週的命宮運勢與命元星運勢。
7. 引用古籍原文，說明紫炁為何星，並列出各書的異說。

AI 可檢索的古籍原文，以七政四餘夫妻宮為例：

> 妻妾一宮與命宮相對，又曰西沒宮。看此宮有何星曜，若見金、木、水星，則主美貌，夫婦和睦。
>
> ——《星學大成》卷六「論妻妾宮」

## 回答範例

以下為 AI 依 Skill 的步驟回答第 1 題的節錄。

**命盤**

| | 年柱 | 月柱 | 日柱 | 時柱 |
|---|---|---|---|---|
| 干支 | 庚午 | 辛巳 | 壬午 | 丁未 |
| 天干十神 | 偏印 | 正印 | 日主 | 正財 |

**古籍**

> 旺則宜洩宜傷，衰則喜幫喜助，子平之理也。
>
> ——《滴天髓》「衰旺」原注

> 若財多身弱，柱無印助，財少身強，柱有比劫，太過不及，皆不為福。
>
> ——《三命通會》卷六「論正財」

**推斷**

- **格局**：巳月所藏的庚金透於年干，取偏印格。
- **強弱**：壬水生於巳月，失令，四支無根，所賴為庚、辛兩印，屬身弱。
- **喜用神**：以金為用神，以水為喜神，火、土偏重為忌。
- **職業**：印星兩透，宜教育、研究、出版、文書、行政等重資歷的工作。身弱而見正財，宜任職或與人合作，不宜獨力舉債創業。

## 連接方法

服務網址為 `https://goodstar.app/mcp`，傳輸方式為 Streamable HTTP，身份驗證選擇「無」。

### 網頁及桌面應用程式

| 工具 | 新增位置 |
|---|---|
| Claude | [Connectors](https://claude.ai/customize/connectors) 頁面，新增自訂連接器（custom connector） |
| ChatGPT | [Plugins](https://chatgpt.com/plugins) 頁面，加號，**Add custom MCP server**，填寫後選擇 **Create as a plugin** |
| WorkBuddy | 左側導覽列「连接器」，右上角「自定义连接器」 |
| Cherry Studio | 設定，MCP 伺服器，新增，「從 JSON 匯入」，或類型選擇「可串流的 HTTP」 |
| Dify | 工具，MCP，新增 MCP 伺服器（HTTP） |
| TRAE | MCP Servers 管理，新增，「手动添加」 |
| Qoder | 設定，MCP，My Servers，**+ Add** |
| Cursor | 編輯 `mcp.json` |
| Cline | 編輯 MCP 設定檔 |
| VS Code | 命令選擇區執行 **MCP: Add Server** |

### 命令列工具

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

### JSON 設定

適用於 Cursor、TRAE、Qoder：

```json
{
  "mcpServers": {
    "goodstar": {
      "url": "https://goodstar.app/mcp"
    }
  }
}
```

適用於 WorkBuddy、CodeBuddy，須寫明 `type`：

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

適用於 Cherry Studio、Cline：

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

其他支援 Streamable HTTP 的 MCP 用戶端，亦可使用上述網址。

## Skill

[`chinese-astrology`](skills/chinese-astrology/SKILL.md) 為配套的 Agent Skill，規定 AI 排盤、查閱古籍與作答的步驟，並要求將命盤數據、古籍原文、釋義與推斷分別列出。適用於 Claude Code、Codex、Cursor 等支援 Agent Skills 的工具。

```bash
npx skills add goodstar-app/chinese-astrology-mcp
```

## 不支援 MCP 時的使用方法

網頁版 AI 未提供 MCP 設定，但能夠開啟網址的，可使用排盤接口，無須安裝、登入或金鑰。複製以下文字，替換出生資料後傳送：

```text
請開啟以下網址取得命盤：
https://goodstar.app/api/v1/chart?date=1990-05-17&time=14:30&gender=female&place=Hong+Kong

再從命理百科目錄中選讀相關文章：
https://goodstar.app/zh-TW/wiki.md

引用古籍原文，判斷性格、事業與婚姻，並註明書名與卷次。
```

| 用途 | 網址 |
|---|---|
| 三種命盤的數據（JSON） | `https://goodstar.app/api/v1/chart?出生資料` |
| 七政四餘盤圖（PNG） | `https://goodstar.app/api/v1/plate.png?出生資料` |
| 搜尋命理百科與古籍數表 | `https://goodstar.app/.well-known/search?q=搜尋文字&lang=zh-TW` |
| 讀取文章全文（Markdown） | 網頁網址後加 `.md`，例如 `https://goodstar.app/zh-TW/qizheng/houses/spouse.md` |

同一網路每日最多呼叫 5000 次，全部參數見[接口說明](https://goodstar.app/zh-TW/chart-api?utm_source=github)。

## 排盤內容

| 命盤 | 回傳內容 |
|---|---|
| 八字 | 四柱干支、日主、十神、藏干、納音、十二長生、大運 |
| 紫微斗數 | 十二宮、主星與輔星、廟旺、生年四化、大限、命主、身主、五行局 |
| 七政四餘 | 命度、身度、命主、十一曜的宮位與宿度、留伏遲速、強弱、廟旺、化曜、神煞、十二宮、守照，另附盤圖 |

- 命盤由排盤程式計算，AI 不參與推算。日、月、五星的位置依星曆計算。
- 出生時間依出生地的經緯度、當年時區與日光節約時間，換算為真太陽時。
- 七政四餘以《鄭氏星案》所載四十張元代星盤校驗，命宮全部相符，三十九張的命度相差不足兩度，資料見 [qizheng-data](https://github.com/goodstar-app/qizheng-data)。
- 盤制、命宮起法、夜子時、起運等設定均可指定，參數見[接口說明](https://goodstar.app/zh-TW/chart-api?utm_source=github)。

## 命理百科

[命理百科](https://goodstar.app/wiki?utm_source=github)的文章註明所據典籍，各書說法不同的一併列出。百科持續擴充中，新增內容無須更新即可查閱。

| 欄目 | 內容 |
|---|---|
| 八字 | 五行、天干地支、合沖刑害、神煞、格局、喜用神、十神、大運與流年，事業、財運、婚姻、合婚、子女、學業 |
| 紫微斗數 | 十四主星、四化、十二宮、格局、派別、大限與流年、合盤，夫妻、官祿、財帛各宮 |
| 七政四餘 | 源流、典籍、解盤步驟、用語，十一曜，二十八宿，十二宮，命度、身宮、大限、小限、流年、用恩仇難、化曜等排盤方法，古籍數表，每週運勢 |
| 大六壬 | 起課之法、九宗門、十二天將、占例、術語 |
| 2027 丁未年 | 十二生肖運勢、犯太歲生肖、化解與禁忌 |

主要引用的典籍：《星學大成》《張果星宗》《鄭氏星案》《三命通會》《淵海子平》《子平真詮》《滴天髓》《紫微斗數全書》《六壬大全》。

## 古籍數表

依《張果星宗》《星學大成》整理，每項列出取值、原文、卷次、篇名與維基文庫網址。

| 數表 | 項數 | 內容 |
|---|---|---|
| 星格 | 151 | 七政入垣、五星隨月等格局 |
| 神煞 | 106 | 文昌等神煞的起法與取值 |
| 化曜 | 47 | 十干化曜、十神化曜等 |
| 用恩仇難 | 14 | 各星的用、恩、仇、難 |
| 廟旺 | 6 | 垣、廟、旺、樂、喜、怒 |
| 大限 | 4 | 各宮大限的年數與限度 |

## 每週運勢

[每週運勢](https://goodstar.app/qizheng/weekly?utm_source=github)每週一期，按七政四餘十二命宮寫工作、財運、感情、健康與須留意之事，並列出所據的天象。AI 排定命宮與命元星後，可以 `weekly_fortune` 查詢本週或下週的內容，尚未發布的一週回傳未發布。

每期分為兩種：

- **命宮運勢**：按十二命宮寫，文中所稱命主即命宮主，為命宮所在之支的主星。
- **命元星運勢**：按命元星寫，晝生取命度所在宿的主星，夜生取身度所在宿的主星。

RSS 訂閱：[每週運勢](https://goodstar.app/zh-TW/qizheng/weekly/feed.xml)、[最新文章](https://goodstar.app/zh-TW/feed.xml)。

## 工具

| 名稱 | 用途 |
|---|---|
| `qizheng_chart` | 七政四餘排盤 |
| `bazi_chart` | 八字排盤 |
| `ziwei_chart` | 紫微斗數排盤 |
| `weekly_fortune` | 依週次取每週運勢 |
| `search` | 搜尋命理百科與古籍數表 |
| `fetch` | 讀取全文 |

六個工具均為唯讀。排盤須提供公曆出生日期、時間與性別。大六壬只提供文章，不提供排盤。

## GoodStar GS-1

[GS-1](https://goodstar.app/gs-1?utm_source=github) 是 GoodStar 研發的專業七政四餘命理 AI，融合果老、琴堂兩派理論，兼採盡三斷法，用於撰寫年運與終身命書，並依同一張命盤回答追問。

GS-1 在 [GoodStar 網站](https://goodstar.app/?utm_source=github)提供，不包含在本 MCP 之內，經 MCP 取得的命盤，由所用的 AI 解讀。

## 使用說明

- 同一網路每日最多呼叫 5000 次。
- 工具不接受姓名，出生資料不寫入伺服器記錄檔。開啟回傳結果中的 `links.page` 時，GoodStar 網站會保存該命盤以供顯示。
- 工具只回傳命盤數據與資料，解讀由所用的 AI 撰寫，僅供參考。
- 資料、文章與盤圖的引用條件見[引用與版權](https://goodstar.app/zh-TW/citation?utm_source=github)。

## 授權

說明、連接設定與 Skill 採用 [MIT 授權](LICENSE)。排盤服務、命理百科、古籍數表與盤圖不在此列，引用條件見[引用與版權](https://goodstar.app/zh-TW/citation?utm_source=github)。

## 聯絡方式

問題與勘誤請提交至 GitHub Issues，或致信 support@goodstar.app 。

本服務由 [GoodStar](https://goodstar.app/?utm_source=github) 提供。網站另設[七政四餘](https://goodstar.app/?utm_source=github)、[八字](https://goodstar.app/bazi-chart?utm_source=github)及[紫微斗數](https://goodstar.app/ziwei-chart?utm_source=github)免費排盤。
