# DbSync

跨平台桌面資料庫比對與複製同步工具，支援 **SQL Server** 與 **PostgreSQL**，協助檢查來源與目的資料庫的結構與資料差異、產生修復 SQL，並將物件與資料分階段複製同步至目的資料庫。

> 本儲存庫僅用於發布 DbSync 各平台預編譯執行檔與版本說明。

## 下載與安裝

請前往 [Releases](https://github.com/walisayu/db-sync/releases) 下載對應作業系統的最新版本（免安裝 .NET 執行環境，解壓縮即可使用）：

- **Windows (x64)**：`DbSync-<version>-win-x64.zip` — 解壓縮後執行 `DbSync.exe`
- **macOS (Apple Silicon)**：`DbSync-<version>-osx-arm64.zip` — 解壓縮後開啟 `DbSync.app`
- **Linux (x64)**：`DbSync-<version>-linux-x64.tar.gz` — 解壓縮後執行 `./DbSync`

> macOS 初次開啟若出現未驗證開發者提示，請於「系統設定 → 隱私權與安全性」中選擇允許開啟，或於應用程式圖示按右鍵選擇「打開」。

## 主要功能

### 1. 資料庫比對
- **結構比對**：比對資料表欄位定義、索引，以及 Primary Key / Foreign Key / Unique 條件約束。
- **資料比對**：提供**快速**、**精確**、**嚴謹**三種模式，支援資料筆數與逐主鍵（PK）內容 Hash 比對。
- **物件比對**：比對 View、Stored Procedure、Function 與 Trigger 的定義內容。
- **修復 SQL 產生**：依比對差異自動產生將目的資料庫修復至與來源一致的 SQL 腳本。
- **比對歷史紀錄**：自動保存歷次比對結果，方便回顧與追蹤。

### 2. 資料庫複製同步
- **支援物件類型**：User-Defined Type、User-Defined Table Type、Sequence、Table、View、Procedure、Function。
- **相依性分析與排序**：分析來源與目的端物件存在狀態與資料筆數，並自動進行拓撲排序。
- **四階段執行**：依序執行 **結構（Schema）→ 資料（Data）→ 索引（Indexes）→ 外鍵（Foreign Keys）**，可一次全部執行或選擇特定階段。

### 3. 連線管理
- 支援 SQL Server 與 PostgreSQL 結構化連線設定與即時連線測試。
- 支援連線設定 JSON 匯入／匯出，方便跨機器搬移設定。
- 提供深色與淺色主題切換。

## 本機資料與隱私說明

連線設定（`connections.json`）與比對歷史紀錄（`compare_history.json`）僅儲存在本機，不會上傳至任何外部伺服器：

- **macOS**：`~/Library/Application Support/DbSync`
- **Windows**：`%AppData%\DbSync`
- **Linux**：`~/.config/DbSync`

> 注意：連線密碼以明碼儲存在本機 `connections.json` 與匯出的 JSON 檔中，請妥善保管設定檔與匯出檔。

## 版權資訊

© 2026 思沛科技 · SPEX Technology Co., Ltd.
[www.spex.com.tw](https://www.spex.com.tw) · sales@spex.com.tw
