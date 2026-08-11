# Claude Code 外接工具設定說明

這個 repo 已經內建 `.mcp.json`，在你本機用 **Claude Code** 打開這個資料夾時，會自動偵測到兩個工具並詢問你是否啟用：

| 工具 | 用途 | 狀態 |
|------|------|------|
| **Firecrawl** | 把網頁洗成乾淨 markdown（去廣告、導覽列、footer） | ✅ 官方，穩定 |
| **Graphify** | 把整個專案解析成知識圖譜，Claude 查圖不必重讀整包 | ✅ 開源，需先建圖 |
| **NotebookLM** | 把資料整理成心智圖／報告／摘要 | ⚠️ 無官方 API，見下方警告，**未內建** |

---

## 1. Firecrawl（推薦，對寫部落格最有感）

抓外部網頁資料來寫文章時，讓 Claude 拿到乾淨文字而不是一堆 HTML 標籤與廣告，官方宣稱可省下最多 80% token。

### 設定步驟
1. 到 <https://www.firecrawl.dev> 註冊，拿一把 API key（格式 `fc-xxxx`）。
2. 複製 `.env.example` 為 `.env`，把 key 填進 `FIRECRAWL_API_KEY`。
3. 啟動 Claude Code 前先載入環境變數：
   ```bash
   set -a; source .env; set +a
   claude
   ```
4. Claude Code 啟動後會問你是否信任 `firecrawl` 這個 MCP server，選允許即可。

> 也可以改用官方 plugin：在 Claude Code 裡打 `/plugin`，搜尋 `firecrawl` 安裝，效果一樣，會多出 `/firecrawl:scrape`、`/firecrawl:crawl` 等指令。

---

## 2. Graphify（讓 Claude 看懂專案結構）

> 提醒：這個部落格 repo 主要是 markdown 與 HTML，Graphify 的「god node／依賴分析」威力在程式碼專案（例如 line-bot）上比較明顯。在這裡它一樣能把文章與檔案關係畫成圖，但收益不如純程式碼專案大。

### 設定步驟
1. 安裝（**注意套件名是雙 y：`graphifyy`**）：
   ```bash
   uv tool install graphifyy    # 建議，隔離環境
   # 或 pipx install graphifyy / pip install graphifyy
   ```
2. 在專案根目錄建圖（純程式碼／檔案結構解析是本機 AST，不需金鑰）：
   ```bash
   graphify extract .           # 產出 graphify-out/graph.json
   ```
   若要做語意萃取，才需要在 `.env` 補 `GEMINI_API_KEY`（或其他 backend）。
3. `.mcp.json` 已設定好 graphify MCP server，指向 `graphify-out/graph.json`。**必須先完成步驟 2 產生 graph.json，這個 server 才起得來**，否則 Claude Code 會顯示該 server 啟動失敗。
4. （可選）讓 Claude 每次優先查圖：
   ```bash
   graphify claude install
   ```

`graphify-out/` 已列入 `.gitignore`，圖檔在本機建，不進版控。

---

## 3. NotebookLM / Gemini Notebook ⚠️ 請先讀完再決定

**這個沒有內建進 `.mcp.json`，是刻意的。** 原因：

- **NotebookLM 目前沒有官方公開 API。** 網路上教「Claude 接 NotebookLM」的做法，幾乎都是**非官方、用瀏覽器自動化去模擬你登入 Google 點網頁**的社群工具。
- 它需要**你本機的 Google 登入 / cookie**，設定繁瑣且脆弱——**Google 一改介面就會壞掉**。
- 也可能牴觸 NotebookLM 的服務條款，帳號風險自負。

### 如果你還是想試
1. 找社群維護的 NotebookLM MCP server（多半基於 Playwright 瀏覽器自動化）。
2. 依它的說明完成 Google 登入授權（通常要餵 cookie 或跑一次互動登入）。
3. 手動加進你的 **使用者層級** MCP 設定，而不是這個 repo 的 `.mcp.json`（避免把脆弱、需個人授權的設定塞給所有協作者）。

### 更務實的替代方案
- 想「讓專案的圖／結構更好懂」→ 用上面的 **Graphify**，或直接請 Claude 幫你畫 **Mermaid** 圖，穩定又進得了版控。
- 想「把一堆資料整理成報告／摘要」→ 直接在 Claude Code 裡叫 Claude 讀檔整理，不必繞一圈 NotebookLM。

---

## 安全備註
- 金鑰只放 `.env`（已被忽略），**絕不要寫進 `.mcp.json` 或任何會進版控的檔案**。`.mcp.json` 用的是 `${FIRECRAWL_API_KEY}` 變數展開，本身不含秘密。
- 第一次啟用任何 MCP server，Claude Code 都會要你確認信任，這是正常且必要的關卡。
