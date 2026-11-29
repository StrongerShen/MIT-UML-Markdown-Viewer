# MIT UML Markdown Viewer

> **MIT: 台灣智造 AI代工**

跨平台 Markdown 與即時 UML（Mermaid + PlantUML）編輯預覽器。  
立即使用 Web 版：**https://mit.com.tw/umlview/** ｜ 前往下載：[Releases v0.2.0](https://github.com/StrongerShen/MIT-UML-Markdown-Viewer/releases/tag/v0.2.0)

隱私權聲明：[繁體中文](docs/privacy.zh-Hant.md) ｜ [English](docs/privacy.en.md) ｜ [日本語](docs/privacy.ja.md) ｜ 授權條款：[MIT LICENSE](LICENSE)

---

## v0.2.0 各平台下載與系統提醒

> **註**：本公開倉庫僅提供使用說明、授權、隱私權聲明與各平台安裝檔，不含應用程式原始碼；GitHub Release 自動產生的 `Source code (zip/tar.gz)` 僅包含本文件倉庫內容。

| 平台 | 檔案名稱 | 適用對象與系統提醒 | 驗證方式 |
| --- | --- | --- | --- |
| **macOS** (Apple Silicon) | `uml-view_0.2.0_macos_aarch64.dmg` | **Developer ID 已簽章並通過 Apple 公證（Notarized）**，下載後可直接開啟拖入 `Applications`。 | 比對下方 SHA-256 |
| **Windows 11/10** (x64) | `uml-view_0.2.0_windows_x64_zh-TW.msi`<br>`uml-view_0.2.0_windows_x64_en-US.msi`<br>`uml-view_0.2.0_windows_x64_ja-JP.msi` | **未簽章** — 瀏覽器下載執行時會顯示 SmartScreen「未知的發行者」，請點「**其他資訊 → 仍要執行**」。 | 比對下方 SHA-256 |
| **Windows 11/10** (x64 EXE) | `uml-view_0.2.0_windows_x64-setup.exe` | **未簽章（含繁中／英文／日文語言選擇器）** — 同樣請點「**其他資訊 → 仍要執行**」。 | 比對下方 SHA-256 |
| **Linux** (amd64) | `uml-view_0.2.0_amd64.deb`<br>`uml-view_0.2.0_amd64.AppImage` | Linux 打包共支援 **3 種格式**（`.deb` / `.rpm` / `.AppImage`；v0.2.0 先提供 `.deb` 與 `.AppImage`）。無 apt 套件庫簽章。`.deb` 可用 `sudo apt install ./uml-view_0.2.0_amd64.deb`（需系統 `libwebkit2gtk-4.1`）；`.AppImage` 請先 `chmod +x` 後執行。 | `sha256sum` 比對 |
| **Android** (arm64) | `uml-view_0.2.0_android_arm64.apk` | **非 Google Play 下載（`tw.mit.umlview`，正式金鑰簽章）** — 安裝時需允許系統「安裝未知來源應用程式」。 | 比對下方 SHA-256 |
| **iOS** | — | **v0.2.0 暫不提供公開 IPA**（待 TestFlight / App Store 上架）。 | — |

### SHA256SUMS.txt

下載頁亦隨附 [SHA256SUMS.txt](https://github.com/StrongerShen/MIT-UML-Markdown-Viewer/releases/download/v0.2.0/SHA256SUMS.txt)：

```text
366974c6dc6f51108849b62d41029aba9401f458463c13b22dbc179b1536dad9  uml-view_0.2.0_amd64.AppImage
1cdd339163d4f7514e490c6fe3994acf514cc9c366ea1a78252fca972cf2f1f4  uml-view_0.2.0_amd64.deb
b4ebd77f69fed1c04ec047b766501ca655cd80d6fe0137811dfb24de8652cbd3  uml-view_0.2.0_android_arm64.apk
0d78f60650551f0a51362c2770767747444b3fccaa546d5fe6e127c1a130a1eb  uml-view_0.2.0_macos_aarch64.dmg
fba81b57041f3f3a73cdab7c2bcb56505ec769c3b3ae414c3163771cd272f14d  uml-view_0.2.0_windows_x64_en-US.msi
6794dbf02c37645743bcbc83c8d24a2043b83759a5d802517b9948c0bb162f9d  uml-view_0.2.0_windows_x64_ja-JP.msi
fca7c0b86f43ffd08ec9dd6a343f00cfc7f259e92492c5fd7cad30ece303935b  uml-view_0.2.0_windows_x64-setup.exe
1a3da4f2bdcf598c6002c1690f607b6361beda72d15cd090dacedc64f0d89be2  uml-view_0.2.0_windows_x64_zh-TW.msi
```

---

## 使用說明

- **雙引擎混寫即時預覽**：同一份 `.md` 文件支援 Markdown 排版、Mermaid（裝置端渲染）與 PlantUML（SVG 渲染）。
- **檢視模式與多語介面**：
  - 桌面版支援「編輯／分割（可拖曳調整比例）／預覽」三模式；手機版提供「編輯／預覽」雙模式。
  - 內建 **中文／EN／日本語** 介面與多領域 UML 範例庫，支援深色／亮色主題切換。
- **開檔、拖曳與檔案關聯**：
  - 支援視窗內拖曳 `.md` 開檔、原生檔案對話框（記住上次開啟目錄），以及從 Ubuntu 檔案總管 / Windows 檔案總管 / macOS Finder 直接以 UML View 開啟 `.md` 檔案。
  - 快捷鍵：`Ctrl+O` / `Cmd+O` 開啟檔案；`Ctrl+S` / `Cmd+S` 開啟匯出選單。
- **匯出功能**：匯出 Markdown（`.md`）、PDF（列印）、單張圖表 SVG / PNG 與複製原始碼。
- **自訂 PlantUML 伺服器**：預設使用 `https://www.plantuml.com/plantuml/svg`，機敏圖表可於「設定」切換為本機 Docker（`http://localhost:8080/svg`）或公司內網自架伺服器。

---

## 授權與隱私權

- **公開授權**：[MIT License](LICENSE)
- **第三方開源聲明**：[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
- **隱私權聲明**：[繁體中文](docs/privacy.zh-Hant.md) ｜ [English](docs/privacy.en.md) ｜ [日本語](docs/privacy.ja.md)
- **製作單位**：[MIT ． MobileIT Technology Co., Ltd.](https://mit.com.tw/)（Changhua, Taiwan · Since 1997）
