# MIT UML Markdown Viewer

> **MIT 台灣智造 AI 代工，Made In Taiwan + Make Innovation Tech.**

跨平台 Markdown 與即時 UML（Mermaid + PlantUML）編輯預覽器。  
立即使用 Web 版：**https://mit.com.tw/umlview/** ｜ 前往下載：[Releases v0.2.5](https://github.com/StrongerShen/MIT-UML-Markdown-Viewer/releases/tag/v0.2.5)

隱私權聲明：[繁體中文](docs/privacy.zh-Hant.md) ｜ [English](docs/privacy.en.md) ｜ [日本語](docs/privacy.ja.md) ｜ 授權條款：[MIT LICENSE](LICENSE)

---

## v0.2.5 各平台下載與系統提醒

> **註**：本公開倉庫僅提供使用說明、授權、隱私權聲明與各平台安裝檔，不含應用程式原始碼；GitHub Release 自動產生的 `Source code (zip/tar.gz)` 僅包含本文件倉庫內容。

| 平台 | 檔案名稱 | 適用對象與系統提醒 | 驗證方式 |
| --- | --- | --- | --- |
| **macOS** (Apple Silicon) | `uml-view_0.2.5_macos_aarch64.dmg` | **Developer ID 已簽章並通過 Apple 公證（Notarized）**，下載後可直接開啟拖入 `Applications`。 | 比對下方 SHA-256 |
| **Windows 11/10** (x64) | `uml-view_0.2.5_windows_x64_zh-TW.msi`<br>`uml-view_0.2.5_windows_x64_en-US.msi`<br>`uml-view_0.2.5_windows_x64_ja-JP.msi` | **未簽章** — 瀏覽器下載執行時會顯示 SmartScreen「未知的發行者」，請點「**其他資訊 → 仍要執行**」。 | 比對下方 SHA-256 |
| **Windows 11/10** (x64 EXE) | `uml-view_0.2.5_windows_x64-setup.exe` | **未簽章（含繁中／英文／日文語言選擇器）** — 同樣請點「**其他資訊 → 仍要執行**」。 | 比對下方 SHA-256 |
| **Linux** (amd64 / x86_64) | `uml-view_0.2.5_amd64.deb`<br>`uml-view_0.2.5_x86_64.rpm`<br>`uml-view_0.2.5_amd64.AppImage` | Linux 打包共支援 **3 種格式**（`.deb` / `.rpm` / `.AppImage`）。`.deb` 適用 Ubuntu/Debian（`sudo apt install ./uml-view_0.2.5_amd64.deb`）；`.rpm` 適用 Fedora/RHEL；`.AppImage` 請先 `chmod +x` 後執行。 | `sha256sum` 比對 |
| **Android** (arm64) | `uml-view_0.2.5_android_arm64.apk` | **非 Google Play 下載（`tw.mit.umlview`，正式金鑰簽章）** — 安裝時需允許系統「安裝未知來源應用程式」。 | 比對下方 SHA-256 |
| **iOS** | — | **v0.2.5 暫不提供公開 IPA**（待 TestFlight / App Store 上架）。 | — |

### SHA256SUMS.txt

下載頁亦隨附 [SHA256SUMS.txt](https://github.com/StrongerShen/MIT-UML-Markdown-Viewer/releases/download/v0.2.5/SHA256SUMS.txt)：

```text
6aaed03ccdc0de3f19e79351664968b9cb2cbe6cc4a19c1cef6650c6a344b423  uml-view_0.2.5_amd64.AppImage
579537ed2d4f2a6e86bd899a0181bb74a7d4b29511d663254a04f0fdc95a2cfc  uml-view_0.2.5_amd64.deb
d497643347abf6fcbfdaa589a613519be95dbd5b7dcac81437a99c4da7911e5a  uml-view_0.2.5_android_arm64.apk
6a1353d90efea9d72d690d2c54ba77c79584f41149975a550c93f9ca7e9b8800  uml-view_0.2.5_macos_aarch64.dmg
2c6e3b6bb2ce49dbbbf5492cfaa2037aeebd5ba8bfb8eb5258dc196cd228935f  uml-view_0.2.5_windows_x64_en-US.msi
e2e51633ed5e77201fc1392cf368e509ee71dbc88d35dc0b55875476629dd751  uml-view_0.2.5_windows_x64_ja-JP.msi
2fcf0ea98faed1533adcbd980c7ad5d0d34fcc426489604b98ebe265226ce5e0  uml-view_0.2.5_windows_x64-setup.exe
a3ee1e5fd06bafdbe1a3b82609a9c8845000e6af3b9b7d330838ac68f8b499e3  uml-view_0.2.5_windows_x64_zh-TW.msi
992bdface56f688f8bc333a73ae42bfdcd82b2e82d57c39b6c5041b20271b075  uml-view_0.2.5_x86_64.rpm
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
- **製作單位**：[MIT 台灣智造 AI 代工，Made In Taiwan + Make Innovation Tech.](https://mit.com.tw/)（Changhua, Taiwan · Since 1997）
