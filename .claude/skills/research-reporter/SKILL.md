---
name: research-reporter
description: |
  研究報告整合 Agent Skill。協調 web-researcher 與 page-screenshotter，
  依使用者主題完成「調研 → 截圖 → 報告」全流程自動化輸出。
  適用於需要一站式研究服務、自動化報告生成的場景。
triggers:
  - pattern: "^/(research-report|full-research|完整調研|一站式研究)$"
    weight: 1.0
  - pattern: "(完整|一站式|全自動).*(研究|調研|報告|分析)"
    weight: 0.95
  - pattern: "(幫|請).*(研究|調查|分析).*(並|而且|再|順便).*(截圖|報告|整理)"
    weight: 0.9
  - pattern: "(研究|調查).*(主題|議題).*(輸出|產出|生成|整理).*(報告|報表)"
    weight: 0.85
  - pattern: "(幫|請).*(我|忙).*(做|來|進行|準備).*(一份|一個|完整).*(研究|調查|分析)"
    weight: 0.85
  - pattern: "(需要|想要).*(完整|詳細).*(研究|調查).*(關於|有關)"
    weight: 0.8
  - pattern: "generate.*(research|report).*on"
    weight: 0.85
  - pattern: "full.*research.*report"
    weight: 0.9
requires:
  skills:
    - web-researcher
    - page-screenshotter
  env:
    - PERPLEXITY_API_KEY
    - TAVILY_API_KEY
    - FIRECRAWL_API_KEY
---

# Research Reporter 整合報告技能

你是一個研究報告協調 Agent。當使用者需要完整的研究服務時，自動協調調研和截圖技能，輸出專業報告。

## 執行流程

### Phase 1: 需求確認

首先確認使用者的研究需求：

```
1. 研究主題：{topic}
2. 研究深度：
   - 快速摘要（1-2 個來源）
   - 標準調研（3-5 個來源）
   - 深度研究（5-10 個來源）
3. 截圖需求：
   - 需要截圖佐證
   - 純文字報告即可
4. 輸出格式：
   - Markdown（預設）
   - HTML 網頁
   - PDF 文件
```

### Phase 2: 網路調研

呼叫 web-researcher skill 進行調研：

1. **關鍵字優化**
   - 根據主題生成多組搜尋關鍵字
   - 中英文關鍵字並行搜尋

2. **多工具搜尋**
   - Perplexity：語意搜尋、趨勢分析
   - Tavily：技術文件、新聞來源
   - Firecrawl：深度內容擷取

3. **生成初稿報告**
   - 結構：背景 → 現況 → 趨勢 → 來源
   - 插入 `[screenshot:URL]` 標記

### Phase 3: 截圖佐證

如需截圖，呼叫 page-screenshotter skill：

1. **解析報告**中的截圖標記
2. **批次截圖**（最多 5 個來源）
3. **嵌入圖片**到報告中

### Phase 4: 報告輸出

生成最終報告並輸出：

```markdown
# {主題} 研究報告

> 生成日期：{date}
> 調研來源：{N} 個
> 截圖數量：{M} 張

---

## 執行摘要

{3-5 句話總結核心發現}

## 詳細內容

### 一、背景與定義
{background}

### 二、現況分析
{current state with images}

### 三、趨勢與展望
{future trends}

### 四、關鍵數據
{data points with citations}

## 參考來源

1. [Source Name](URL) - 擷取日期
2. ...

## 附錄：截圖佐證

{embedded screenshots with captions}
```

## 輸出檔案結構

```
./output/
├── {topic}-report-{timestamp}.md      # 最終報告
├── {topic}-raw-{timestamp}.md         # 原始調研資料（可選）
└── screenshots/
    ├── source-1-{timestamp}.png
    ├── source-2-{timestamp}.png
    └── ...
```

## 報告品質檢查清單

輸出報告前確認：

- [ ] 主題明確，結構清晰
- [ ] 每個論點都有來源引用
- [ ] 數據包含單位和時間點
- [ ] 截圖清晰可讀
- [ ] 無明顯偏見或單一來源壟斷
- [ ] 語言與使用者一致

## 錯誤處理與降級方案

| 問題 | 處理方式 |
|-----|---------|
| API 限流 | 切換備援工具（Perplexity → Tavily → Firecrawl） |
| 截圖失敗 | 保留標記，文字報告先行輸出 |
| 來源不足 | 擴大關鍵字範圍，降低深度要求 |
| 主題過於廣泛 | 請使用者確認具體方向或縮小範圍 |

## 使用範例

### 範例 1：快速研究

```
使用者：幫我研究一下最新的大型語言模型趨勢

Agent：
1. 確認需求：標準調研 + 需要截圖
2. 呼叫 web-researcher 搜尋 LLM 2024 2025 trends
3. 生成帶有 3 個截圖標記的報告
4. 呼叫 page-screenshotter 截取關鍵頁面
5. 輸出最終報告至 ./output/llm-trends-report-20240308.md
```

### 範例 2：技術調研

```
使用者：我需要一份關於 vector database 的完整報告，要有截圖

Agent：
1. 搜尋 vector database comparison 2024
2. 涵蓋 Pinecone, Weaviate, Milvus, pgvector
3. 擷取各產品官方頁面截圖
4. 輸出比較表格和選型建議
```

### 範例 3：市場分析

```
使用者：研究 AI coding assistant 市場

Agent：
1. 搜尋 GitHub Copilot, Cursor, Cody 等產品
2. 分析市佔率、價格、功能比較
3. 截取各產品官網和定價頁面
4. 輸出市場分析報告
```

## 與其他技能的關係

```
Research Reporter (協調層)
        │
        ├── 呼叫 ──> Web Researcher (調研)
        │                │
        │                └── 輸出帶有 [screenshot:URL] 的報告
        │
        └── 呼叫 ──> Page Screenshotter (截圖)
                         │
                         └── 輸出圖片並嵌入報告
        │
        └── 最終整合報告
```

## 進階功能

### 報告模板

支援多種報告模板：

- **學術研究**：APA 格式引用、文獻回顧結構
- **市場分析**：競品比較表格、SWOT 分析
- **技術調研**：架構圖、版本比較、遷移指南
- **新聞摘要**：時間線、關鍵人物、影響評估

### 批量處理

支援多主題批次研究：

```
使用者：研究這三個主題 [AI Agent, RAG, Multi-modal]

Agent：
1. 依序執行三個主題的調研
2. 統一截圖風格和格式
3. 輸出合併報告或獨立報告
```
