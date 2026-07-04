# APCS 升學與程式學習知識庫 (APCS & College Admissions Wiki)

> [!NOTE]
> 本專案是一個專為高中生準備 APCS（大學程式設計先修檢測）以及學習歷程、大學多元入學管道（如個人申請、特殊選才）所設計的知識庫系統。本庫以 Obsidian 筆記系統為核心，搭配 CLI 索引工具與自動化爬取指令，將「愷哥程式」等專家的優質網誌文章系統化地整理為結構性的知識圖譜。

---

## 🚀 核心功能與特色

*   **Obsidian 雙向鏈結**：`wiki/` 目錄可以直接做為 Obsidian 的儲存庫（Vault），使用 `[[wikilinks]]` 可視化連結概念、人物與升學管道。
*   **LLM Wiki CLI 整合**：利用輕量化的 `llmwiki-cli` 命令列工具，自動維護主索引檔 [index.md](wiki/index.md)，並隨時進行健康檢查與雙向連結掃描。
*   **自動化 FB 貼文擷取**：專案內置 Playwright 自動化擷取指令與圖片過濾下載腳本，能一鍵將網頁貼文解析為符合 Obsidian 標準的 Markdown 與高解析度附圖。

---

## 📂 專案目錄結構

```text
├── .agents/                    # AI Agent 技能配置與自動化腳本
│   └── skills/fb-to-mkdn/      # FB 貼文自動化擷取技能 (Python)
├── wiki/                       # 知識庫核心目錄 (Obsidian 儲存庫根目錄)
│   ├── .obsidian/              # Obsidian 設定檔與外掛
│   ├── index.md                # 知識庫主索引（由 CLI 自動更新維護）
│   ├── raw/                    # 原始貼文存檔目錄 (貼文 immutable 原文)
│   │   └── assets/             # 貼文附隨之高解析度原圖與檔案
│   ├── sources/                # 貼文摘要與導讀頁面
│   ├── concepts/               # 核心概念（如APCS組、學習歷程、洗研等）
│   ├── entities/               # 實體與人物（如愷哥、英檢檢定、APCS檢定等）
│   └── synthesis/              # 跨領域綜合分析與升學戰略
├── .gitignore                  # Git 忽略設定（過濾本地設定與執行快取）
├── AGENTS.md                   # 代理人操作原則與工作流規範
├── SCHEMA.md                   # 知識庫架構、語法與指令說明書
└── README.md                   # 本說明檔
```

---

## 🛠️ 快速開始

### 1. 安裝環境與依賴項目

本專案的自動化腳本使用 Python 與 Playwright 進行瀏覽器自動化網頁擷取。請確保您已安裝 Python 3.8+，並執行以下指令安裝依賴：

```bash
# 安裝 Playwright 及相關爬蟲套件
pip install playwright beautifulsoup4 pillow

# 初始化 Playwright 瀏覽器核心
playwright install chromium
```

### 2. 使用 llmwiki-cli 管理知識庫

本專案配置有 active 的 wiki 工作區。在使用前，請確保已全域安裝 `llmwiki-cli`（可選，以利自動維護索引）：

```bash
# 安裝 CLI 工具
npm install -g llmwiki-cli
```

安裝後即可在專案根目錄下使用以下指令：

```bash
# 檢查知識庫健康狀況（偵測斷頭連結、孤立頁面等）
wiki lint

# 查看目前知識庫頁面統計與連結數
wiki status
```

### 3. 開啟 Obsidian 進行視覺化閱讀

1. 下載並安裝 [Obsidian](https://obsidian.md/)。
2. 選擇「開啟資料夾作為儲存庫」（Open folder as vault）。
3. 選擇本專案目錄底下的 **`wiki/`** 資料夾。
4. 即可在 Obsidian 中透過「關係圖譜」（Graph View）直觀瀏覽 APCS 升學邏輯與多元入學策略。

---

## 📝 知識庫編輯規範

1.  **檔名命名**：檔案名稱一律使用「連字號」命名，例如 `my-concept-name.md`。
2.  **Raw 原始碼**：存放在 `wiki/raw/` 的原文必須完全保持 Immutable，不可隨意修改原作者之字句。
3.  **Wiki 頁面寫入**：若要新增或變更 `wiki/` 底下的頁面，建議透過 `wiki write` 命令更新以維持 `wiki/index.md` 主索引與全域關係的即時同步。

---

🔗 **快速連結**：
*   [開啟主索引](wiki/index.md)

