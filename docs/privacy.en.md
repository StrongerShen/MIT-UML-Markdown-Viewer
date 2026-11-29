# Privacy Statement (English)

## Overview

The MIT UML Markdown Viewer application places high value on user privacy, collecting, storing, or transmitting no personal identifiable information.

## Data Collection and Use Policy

- **No Account System**: The application has no registration, login, or authentication functionality. Users are not required to provide any account information.
- **No Analytics/Telemetry/Ads**: The application does not include any third-party analytics services (e.g., Google Analytics), does not collect usage telemetry data, and does not display any form of advertising.
- **Mermaid Fully Local Rendering**: All Mermaid diagrams are rendered locally on the user's device. No server-side processing is involved, ensuring that diagram content does not leak.

## PlantUML Connection Description

- **Default Behavior**: The PlantUML feature by default sends a deflate-encoded URL GET request to https://www.plantuml.com/plantuml/svg to convert diagrams into SVG format.
- **Recommendation for Sensitive Diagrams**: Users handling sensitive or confidential diagrams are strongly advised to switch to a locally running Docker instance or a self-hosted PlantUML endpoint in the settings, to avoid diagram content being transmitted to a third-party server.

## File Handling Policy

- **Files Only Read/Write on Device**: All user-uploaded or generated files are stored locally on the device and are not uploaded to any cloud server, nor do they leak to any third party.
- **localStorage 6 Keys**: The application stores the following 6 keys in localStorage, used solely to remember user preferences and state:
  1. `window-position` - Window position coordinates
  2. `window-size` - Window size
  3. `sidebar-collapse` - Sidebar collapse state
  4. `current-file` - Currently opened file path
  5. `editor-theme` - Editor theme setting
  6. `font-size` - Font size
- **IndexedDB Storage**:
  - `markdown-uml-viewer-cache` - Markdown source code cache
  - `svg-cache` - Rendered SVG diagram cache

## Controller/Contact Information

- **Controller**: MIT 台灣智造 AI 代工，Made In Taiwan + Make Innovation Tech.
- **Website**: https://mit.com.tw/

For any questions or concerns regarding this privacy statement, please contact us via https://mit.com.tw/.