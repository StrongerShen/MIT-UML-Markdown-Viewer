# MIT UML Markdown Viewer

> **MIT 台灣智造 AI 代工，Made In Taiwan + Make Innovation Tech.**

跨平台 Markdown 與即時 UML（Mermaid + PlantUML）編輯預覽器。  
立即使用 Web 版：**https://mit.com.tw/umlview/** ｜ 前往下載：[Releases v0.3.0](https://github.com/StrongerShen/MIT-UML-Markdown-Viewer/releases/tag/v0.3.0)

隱私權聲明：[繁體中文](docs/privacy.zh-Hant.md) ｜ [English](docs/privacy.en.md) ｜ [日本語](docs/privacy.ja.md) ｜ 授權條款：[MIT LICENSE](LICENSE)

---

## v0.3.0 各平台下載與系統提醒

> **註**：本公開倉庫僅提供使用說明、授權、隱私權聲明與各平台安裝檔，不含應用程式原始碼；GitHub Release 自動產生的 `Source code (zip/tar.gz)` 僅包含本文件倉庫內容。

| 平台 | 檔案名稱 | 適用對象與系統提醒 | 驗證方式 |
| --- | --- | --- | --- |
| **macOS** (Apple Silicon) | `uml-view_0.3.0_macos_aarch64.dmg` | **Developer ID 已簽章並通過 Apple 公證（Notarized）**，下載後可直接開啟拖入 `Applications`。 | 比對下方 SHA-256 |
| **Windows 11/10** (x64) | `uml-view_0.3.0_windows_x64_zh-TW.msi`<br>`uml-view_0.3.0_windows_x64_en-US.msi`<br>`uml-view_0.3.0_windows_x64_ja-JP.msi` | **未簽章** — 瀏覽器下載執行時會顯示 SmartScreen「未知的發行者」，請點「**其他資訊 → 仍要執行**」。 | 比對下方 SHA-256 |
| **Windows 11/10** (x64 EXE) | `uml-view_0.3.0_windows_x64-setup.exe` | **未簽章（含繁中／英文／日文語言選擇器）** — 同樣請點「**其他資訊 → 仍要執行**」。 | 比對下方 SHA-256 |
| **Linux** (amd64 / x86_64) | `uml-view_0.3.0_amd64.deb`<br>`uml-view_0.3.0_x86_64.rpm`<br>`uml-view_0.3.0_amd64.AppImage` | Linux 打包共支援 **3 種格式**（`.deb` / `.rpm` / `.AppImage`）。`.deb` 適用 Ubuntu/Debian（`sudo apt install ./uml-view_0.3.0_amd64.deb`）；`.rpm` 適用 Fedora/RHEL；`.AppImage` 請先 `chmod +x` 後執行。 | `sha256sum` 比對 |
| **Android** (arm64) | `uml-view_0.3.0_android_arm64.apk` | **非 Google Play 下載（`tw.mit.umlview`，正式金鑰簽章）** — 安裝時需允許系統「安裝未知來源應用程式」。 | 比對下方 SHA-256 |
| **iOS** | — | **v0.3.0 暫不提供公開 IPA**（待 TestFlight / App Store 上架）。 | — |

### SHA256SUMS.txt

下載頁亦隨附 [SHA256SUMS.txt](https://github.com/StrongerShen/MIT-UML-Markdown-Viewer/releases/download/v0.3.0/SHA256SUMS.txt)：

```text
f3552d1cb677ee26599e68ee0942d10c008d3fffa0d2d1ef23120a4de0c535a1  uml-view_0.3.0_amd64.AppImage
3017aa9eeade8d5f6221a0bd0daf8164de2711e2a82a673b8578a354488e74e2  uml-view_0.3.0_amd64.deb
0ba6c9f2d4d590443e9e511679572dc43aebecf267193be9dbb2d6b84c140415  uml-view_0.3.0_android_arm64.apk
724804ae1fdbd47a8baed75ecca7f0d7b2ced744c5eb1d1662e03b29df8f2cde  uml-view_0.3.0_macos_aarch64.dmg
085c3b0fed40fb974bbafa5c9a6c1b3b2200af6c56c9b23f3817803913423eff  uml-view_0.3.0_windows_x64_en-US.msi
b6c191c7a0546ffcb796c55346134c402dde242c9b185b158e77e380d097b692  uml-view_0.3.0_windows_x64_ja-JP.msi
97154a0ba5e3b5b7b4af59f0fbdf9052c7d15e73c87423bb2677fc064456e0b1  uml-view_0.3.0_windows_x64-setup.exe
ddf9b77c1617a257c616418775d98d8f977058f48b9d5f56b97b78cc80026382  uml-view_0.3.0_windows_x64_zh-TW.msi
56334b3df5e6e375ae3d91b6694fac8ad3b89c7569a1caee3160eefec42551bc  uml-view_0.3.0_x86_64.rpm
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
