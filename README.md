# Web Researcher Agent Skills

一套完整的 Claude Code Agent Skills，用於自動化網路調研、截圖佐證與報告生成。

## 功能概覽

| Skill | 功能 | 觸發方式 |
|-------|------|---------|
| **web-researcher** | 多來源網路調研 | `/research`, `/調研` 或自然語言 |
| **page-screenshotter** | 網頁自動截圖 | `/screenshot`, `/截圖` 或標記解析 |
| **research-reporter** | 一站式完整報告 | `/research-report`, `/完整調研` |

## 快速開始

### 1. 安裝環境

```bash
# 複製環境變數範例
cp .env.example .env

# 編輯 .env，填入你的 API Keys
vi .env
```

### 2. 設定 API Keys

請至以下服務取得 API Key：

- **Perplexity**: https://www.perplexity.ai/settings/api
- **Tavily**: https://tavily.com/
- **Firecrawl**: https://www.firecrawl.dev/

編輯 `.env` 檔案：

```bash
PERPLEXITY_API_KEY=pplx-your-key
TAVILY_API_KEY=tvly-your-key
FIRECRAWL_API_KEY=fc-your-key
```

### 3. 使用 Skills

Claude Code 會自動載入 `.claude/skills/` 目錄下的 skills。

## 使用範例

### 範例 1：快速調研

```
你：幫我研究 AI Agent 框架的最新趨勢

Claude：
🔍 正在使用 web-researcher skill 進行調研...
📊 搜尋了 8 個來源
📝 生成報告至 ./output/research-ai-agent-20240308.md
```

### 範例 2：截圖佐證

```
你：幫這份報告截圖 ./output/research-ai-agent.md

Claude：
📸 正在使用 page-screenshotter skill...
✅ 成功截取 3/3 個網頁
🖼️ 圖片儲存至 ./output/screenshots/
📝 報告已更新，圖片已嵌入
```

### 範例 3：完整研究

```
你：我需要一份關於 vector database 的完整報告，要有截圖

Claude：
📋 正在使用 research-reporter skill...
🔍 Phase 1: 網路調研 (Perplexity + Tavily)
📸 Phase 2: 網頁截圖 (3 個關鍵來源)
📄 Phase 3: 整合報告
✅ 報告完成：./output/vector-database-report-20240308143025.md
```

## Skills 詳細說明

### web-researcher

專業網路調研 Agent，支援多來源搜尋：

- **Perplexity Sonar**: 語意搜尋、趨勢分析
- **Tavily Search**: 深度爬取、技術文件
- **Firecrawl**: SPA/動態頁面擷取

輸出格式：
```markdown
# 主題調研報告

## 摘要
...

## 一、背景介紹
...

## 二、現況分析
...

## 三、趨勢與展望
...

## 四、參考來源
...

[screenshot:URL1]
[screenshot:URL2]
```

### page-screenshotter

網頁截圖輔助 Agent：

- 支援全頁、視窗、元素截圖
- 響應式裝置模擬（Desktop/Tablet/Mobile）
- 自動解析 `[screenshot:URL]` 標記
- 批次處理多個 URL

### research-reporter

整合協調 Agent：

- 協調調研與截圖 skills
- 自動化「調研 → 截圖 → 報告」流程
- 支援多種報告模板
- 輸出專業 Markdown 報告

## 檔案結構

```
.
├── .claude/
│   └── skills/
│       ├── web-researcher/
│       │   └── SKILL.md      # 網路調研技能
│       ├── page-screenshotter/
│       │   └── SKILL.md      # 截圖輔助技能
│       └── research-reporter/
│           └── SKILL.md      # 整合報告技能
├── .env.example              # 環境變數範例
├── .env                      # 環境變數（需自行建立）
├── README.md                 # 本文件
└── output/                   # 輸出目錄（自動建立）
    ├── *.md                  # 調研報告
    └── screenshots/          # 截圖檔案
```

## 工具優先序

技能使用 **Progressive Disclosure** 架構，Agent 會依序嘗試：

1. **Perplexity**（優先）：語意理解強、附引用來源
2. **Tavily**（備援）：結果多元、支援深度爬取
3. **Firecrawl**（備援）：全頁 Markdown 轉換

## 常見問題

### Q: API Key 用量如何？
A:
- Perplexity: 依 token 數計費
- Tavily: 每月有免費額度
- Firecrawl: 依爬取頁數計費

### Q: 截圖失敗怎麼辦？
A: 技能會自動標記失敗的 URL，並繼續處理其他項目。常見原因：
- 網頁需要登入
- 網頁載入超時
- 選擇器無效

### Q: 可以自訂報告格式嗎？
A: 可以，在呼叫 skill 時指定模板類型：
- 學術研究
- 市場分析
- 技術調研
- 新聞摘要

## 安全性注意事項

- API Keys 儲存於 `.env` 檔案，**請勿上傳至版本控制**
- 建議在 `.gitignore` 中加入 `.env`
- 截圖技能需要瀏覽器權限，請確保在安全環境執行

## 授權

MIT License
