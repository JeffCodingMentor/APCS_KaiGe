# 詳讀 SCHEMA.md 檔並確認有哪些 skills 可使用

## 人機協作與操作原則 (Approvals & Tool Use)
1. **減少 Approve 次數**: 
   * 優先使用內建工具（如 `write_to_file`、`replace_file_content`、`multi_replace_file_content`）來讀寫或修改檔案。這些工具直接與檔案系統對接，**不需要使用者手動批准 (Approve)**。
   * 避免將多個小修改拆成多條終端機腳本執行；如果必須執行指令，應整合至單一腳本並**一次性執行**。
2. **背景代理人 (Sub-agents) 限制**:
   * 背景執行的子代理人（如自訂 sub-agents 或 `self`）如果呼叫需要使用者授權的工具/指令（例如執行 Python 腳本或用瀏覽器外掛），**會因為沒有 UI 提示而無限期卡住 (hang)**。
   * 凡是需要指令執行的工作（例如執行 Playwright 或 Selenium 進行網頁爬取），**必須在主代理人 (Main Agent) 中直接執行**，以確保使用者能正常收到 Approve 提示並給予授權。

## Facebook 貼文擷取工作流 (FB Ingestion Guidelines)
1. **防爬與防截斷機制**:
   * 正常的 HTTP GET 請求（例如 `read_url_content`）在 Facebook 頁面會被截斷（僅能讀取前半段預覽文字）。
   * 必須使用瀏覽器自動化工具（如 **Playwright** 或 **Selenium**，兩者已預裝於環境中）載入完整的 DOM。
   * 為防止 Facebook 的 Headless 檢測，應在瀏覽器啟動時設定合適的 `user_agent`。
   * 即使頁面出現「在 Facebook 查看更多」的登入阻擋彈窗，貼文的完整文字與圖片資訊其實已經加載在背景的 DOM 中，可直接透過 BeautifulSoup 尋找 `dir="auto"` 的 `div` 並擷取完整內容，不需強行點擊關閉彈窗。
2. **圖片與素材下載**:
   * 解析貼文時，若包含剛好 1 張圖片，應從 CDN 下載並更名為 `Pasted image YYYYMMDDHHMMSS.png` 存至 `raw/assets/` 下。
3. **Markdown 格式規範**:
   * 新增至 `raw/` 的檔案檔名應為貼文標題。
   * frontmatter 必須包含 `title`、`source`、`author`、`created`、`tags: ["facebook"]`。
   * 內容必須依句意結構進行分段，並加粗（`**`）關鍵詞與重要論點。
   * **附圖連結規範**：尾端嵌入下載的圖片時，**必須使用 Obsidian 專用 Wikilink 格式且加上 `assets/` 前綴**（例如 `![[assets/Pasted image YYYYMMDDHHMMSS.png]]`），以確保圖片在 Obsidian 內能正常預覽。
4. **重複貼文偵測與防重機制**:
    * 在執行 `fetch_fb.py` 擷取完貼文後，**必須立即執行 `python .agents/skills/fb-to-mkdn/scripts/check_duplicate.py`** 進行重複貼文偵測。
    * 若檢測到重複贴文，應即時主動向使用者回報該檔案已存在，並詢問使用者是否要跳過或覆蓋，以防止意外覆蓋使用者手動修改的筆記內容。

讀完後回應"可以開始了"