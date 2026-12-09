# DbSync

跨平台桌面資料庫比對與複製同步工具，支援 **SQL Server** 與 **PostgreSQL**，協助檢查來源與目的資料庫的結構與資料差異、產生修復 SQL，並將物件與資料分階段複製同步至目的資料庫。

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

## 技術架構

採用四層分層架構，以 **.NET 10** 與 **Avalonia 12** 開發，支援 **Native AOT** 原生編譯：

```text
Source/
├── DbSync.slnx                 # 解決方案檔
├── Directory.Build.props       # 共用建置設定（net10.0、版本號）
├── DbSync.Domain/              # 核心領域模型、列舉、例外與服務／儲存庫介面
├── DbSync.Application/         # 比對引擎（CompareEngine）、複製引擎（CopyEngine）、修復 SQL 產生器
├── DbSync.Infrastructure/      # SQL Server / PostgreSQL 驅動實作與本機 JSON 持久化
├── DbSync.App/                 # Avalonia 12 桌面介面（MVVM、Compiled Bindings）
├── DbSync.Domain.Tests/        # Domain 層 xUnit 單元測試
└── DbSync.Application.Tests/   # Application 層 xUnit 單元測試
```

### 主要套件
- [Avalonia](https://avaloniaui.net/) 12.2.1（Fluent 主題、編譯綁定）
- [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) 8.4.2
- [Microsoft.Data.SqlClient](https://github.com/dotnet/SqlClient) 8.0.0
- [Npgsql](https://www.npgsql.org/) 11.0.0
- [xUnit](https://xunit.net/) 2.9.3

## 開發與建置

### 環境需求
- [.NET 10 SDK](https://dotnet.microsoft.com/)

### 常用指令

```bash
# 建置整個解決方案
dotnet build DbSync.slnx

# 啟動桌面應用程式
dotnet run --project DbSync.App

# 執行單元測試
dotnet test DbSync.slnx
```

### 發布 Native AOT 執行檔

專案已預設啟用 `PublishAot`，需在目標作業系統本機編譯（或由 `.github/workflows/release.yml` 於 GitHub Actions 雲端自動完成三平台編譯並發布至公開儲存庫 `walisayu/db-sync`）：

```bash
# Windows (x64，需於 Windows 執行)
dotnet publish DbSync.App -c Release -r win-x64 -o ./publish/win-x64

# macOS (Apple Silicon，需於 macOS 執行)
dotnet publish DbSync.App -c Release -r osx-arm64 -o ./publish/osx-arm64

# Linux (x64，需於 Linux 執行並安裝 clang、zlib1g-dev)
dotnet publish DbSync.App -c Release -r linux-x64 -o ./publish/linux-x64
```

> 推送版本標籤（例如 `git tag v2.0.0 && git push origin v2.0.0`）或於 GitHub Actions 手動觸發 `Build & Publish Public Release`，即會自動執行單元測試、三平台 Native AOT 編譯，並將壓縮檔與 `SHA256SUMS.txt` 發布至 `walisayu/db-sync` 的 Releases。

## 本機資料與隱私說明

連線設定（`connections.json`）與比對歷史紀錄（`compare_history.json`）僅儲存在本機，不會上傳至任何外部伺服器：

- **macOS**：`~/Library/Application Support/DbSync`
- **Windows**：`%AppData%\DbSync`
- **Linux**：`~/.config/DbSync`

> 注意：連線密碼以明碼儲存在本機 `connections.json` 與匯出的 JSON 檔中，請妥善保管設定檔與匯出檔。

## 版權資訊

© 2026 思沛科技 · SPEX Technology Co., Ltd.
[www.spex.com.tw](https://www.spex.com.tw) · sales@spex.com.tw
