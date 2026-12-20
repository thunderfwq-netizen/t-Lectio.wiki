<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Gelistirici-ve-Katki-Rehberi) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Guia-de-Desarrollo-y-Contribucion)

</div>

---
# 👨‍💻 Developer & Contributor Guide

## 🚀 Local Setup (macOS)

```bash
brew install xcodegen
git clone https://github.com/thunderfwq-netizen/t-Lectio.git
cd t-Lectio
xcodegen generate
open PDFTakip.xcodeproj
```

> [!NOTE]
> `project.yml` auto-scans `PDFTakip/` (`excludes: ["Resources/Info.plist"]`). Whenever you add new Swift files, simply re-run `xcodegen generate`.

## 🧩 Adding a New Cloud STT Engine

1. **`Models/ReadingSessionModels.swift`:** Add a new `STTEngineMode` case with its metadata (`apiKeyConsoleURL`, `freeTierBadge`, `estimatedHourlyCostUSD`, `defaultFreeLimitMinutes`).
2. **`Audio/CloudSTTStreamingService.swift`:** Wire the 16 kHz mono PCM16 stream to the provider's WebSocket or HTTP endpoint.
3. **`Audio/SpeechPipelineCoordinator.swift` & `Views/StealthDiagnosticsHUD.swift`:** Update the exhaustive `switch` blocks and add a short HUD tag.
4. **Run the Full Test Suite:**
   ```bash
   xcodebuild test -project PDFTakip.xcodeproj -scheme PDFTakip -destination 'platform=iOS Simulator,name=iPhone 16'
   ```

## 🕵️ Stealth Diagnostics HUD (`StealthDiagnosticsHUD.swift`)

Tap the hidden top-bar trigger **5 times** to reveal a draggable live telemetry strip displaying **RAM (MB)**, **FPS**, **Frame Hitches**, **Thermal State**, **Engine Tag**, and **Match Latency (ms)** with one-tap JSON clipboard export.
