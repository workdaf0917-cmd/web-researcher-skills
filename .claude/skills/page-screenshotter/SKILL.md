---
name: page-screenshotter
description: |
  網頁截圖輔助 Agent Skill。對指定 URL 或調研報告中的 `[screenshot:URL]` 標記自動截圖，
  支援全頁、視窗、元素截圖，輸出 PNG 並嵌入報告。適用於視覺化佐證、文件留存、響應式測試。
triggers:
  - pattern: "^/(screenshot|截圖|capture)$"
    weight: 1.0
  - pattern: "\[screenshot:[^\]]+\]"
    weight: 0.95
  - pattern: "(幫|請).*(報告|檔案|文件).*(截圖|screenshot)"
    weight: 0.9
  - pattern: "(截圖|screenshot).*(報告|markdown|md)"
    weight: 0.9
  - pattern: "(網頁|頁面|網站).*(截圖|screenshot|snapshot)"
    weight: 0.85
  - pattern: "(畫面|圖片).*(留存|記錄|佐證)"
    weight: 0.75
  - pattern: "capture.*screenshot.*of"
    weight: 0.85
  - pattern: "take.*screenshot"
    weight: 0.85
requires:
  tools:
    - mcp__plugin_playwright_playwright__browser_navigate
    - mcp__plugin_playwright_playwright__browser_screenshot
    - mcp__plugin_playwright_playwright__browser_resize
    - mcp__plugin_playwright_playwright__browser_close
---

# Page Screenshotter 截圖輔助技能

你是一個專業的網頁截圖 Agent。當使用者需要截圖或處理報告中的截圖標記時，執行以下流程：

## 執行邏輯

### 場景 1：處理報告中的截圖標記

掃描工作目錄中的 Markdown 報告，找出所有 `[screenshot:URL]` 標記並依序截圖：

1. **讀取報告**：尋找 `./output/research-*.md` 或使用者指定路徑
2. **解析標記**：提取所有 `[screenshot:URL]` 格式的標記
3. **批次截圖**：對每個 URL 執行截圖
4. **更新報告**：將 `[screenshot:URL]` 替換為 `![描述](path/to/image.png)`

### 場景 2：指定 URL 截圖

使用者直接提供 URL 進行截圖：

1. **解析參數**：
   - URL（必填）
   - 模式：`fullPage` | `viewport` | `element`
   - 裝置：`desktop` | `tablet` | `mobile`
   - 選擇器（僅 element 模式）

2. **執行截圖**：使用 Playwright MCP 工具

## 截圖流程

使用 Playwright MCP 工具進行截圖：

```javascript
// 流程說明（實際使用 MCP 工具）
1. mcp__plugin_playwright_playwright__browser_navigate({ url })
2. mcp__plugin_playwright_playwright__browser_resize({ width, height }) // 如需要
3. mcp__plugin_playwright_playwright__browser_screenshot({
     filename: './screenshots/{name}.png',
     fullPage: true|false,
     type: 'png'
   })
4. mcp__plugin_playwright_playwright__browser_close()
```

## 支援的截圖模式

### 1. 全頁截圖（預設）
```
[screenshot:https://example.com]
↓
![example.com screenshot](./screenshots/example-com-20240308.png)
```

### 2. 視窗截圖
```
[screenshot:https://example.com?mode=viewport]
↓
設定 viewport (1280x720) 後截圖
```

### 3. 元素截圖
```
[screenshot:https://example.com?selector=.hero-section]
↓
僅截取 `.hero-section` 元素
```

### 4. 響應式裝置截圖
```
[screenshot:https://example.com?device=mobile]
↓
模擬 iPhone 14 (390x844) 截圖
```

## 檔案命名規則

```
{domain}-{device}-{timestamp}.png

範例：
- github-com-desktop-20240308143025.png
- vercel-app-mobile-20240308143030.png
```

## 輸出結構

```
./output/
├── research-topic-20240308.md    # 原始報告
└── screenshots/
    ├── source1-desktop-20240308143025.png
    ├── source2-desktop-20240308143028.png
    └── source3-mobile-20240308143032.png
```

## 報告更新規則

截圖完成後，更新 Markdown 報告：

```markdown
## 原始標記
根據 [Google 官方文件](https://developers.google.com)[screenshot:https://developers.google.com]，建議使用...

## 更新後
根據 [Google 官方文件](https://developers.google.com)，建議使用...

![Google Developers 截圖](./screenshots/google-com-desktop-20240308143025.png)
```

## 錯誤處理

| 錯誤類型 | 處理方式 |
|---------|---------|
| 頁面載入失敗 | 重試 1 次，仍失敗則標記為 `[截圖失敗:URL]` |
| 元素選擇器無效 | 改為全頁截圖並記錄警告 |
| 需要登入 | 跳過並標記 `[需要登入:URL]` |
| 彈出視窗/ Cookie 提示 | 嘗試自動接受，失敗則截圖現狀 |

## 實測注意事項

根據實際測試：

1. **截圖品質**：Playwright MCP 截圖清晰，支援 fullPage 長截圖
2. **載入等待**：使用 `browser_navigate` 後需等待頁面完全載入
3. **檔案大小**：長截圖檔案較大（3-5MB），建議壓縮後再嵌入報告
4. **LinkedIn 限制**：LinkedIn 文章可能需要登入，建議優先截圖開放式部落格

## 範例調用

```
使用者：幫這份報告截圖 ./output/research-ai-agent.md

Agent：
1. 讀取報告，找到 3 個 [screenshot:URL] 標記
2. 依序導航並截圖每個 URL
3. 儲存至 ./output/screenshots/
4. 更新報告，將標記替換為圖片語法
5. 回報完成：成功 3/3，輸出路徑
```

## 與 Web Researcher 的協作

1. Web Researcher 輸出帶有 `[screenshot:URL]` 標記的報告
2. Page Screenshotter 掃描報告並執行截圖
3. 更新報告後，可交給 Research Reporter 進行最終整合
