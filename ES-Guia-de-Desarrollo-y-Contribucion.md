<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Gelistirici-ve-Katki-Rehberi) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Developer-and-Contributor-Guide) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 👨‍💻 Guía de Desarrollo y Contribución

## 🚀 Entorno Local (macOS)

```bash
brew install xcodegen
git clone https://github.com/thunderfwq-netizen/t-Lectio.git
cd t-Lectio
xcodegen generate
open PDFTakip.xcodeproj
```

> [!NOTE]
> `project.yml` escanea automáticamente `PDFTakip/` (`excludes: ["Resources/Info.plist"]`). Tras añadir archivos Swift nuevos, basta con ejecutar `xcodegen generate`.

## 🧩 Cómo Añadir un Nuevo Motor STT en la Nube

1. **`Models/ReadingSessionModels.swift`:** Añade el nuevo caso en `STTEngineMode` con sus metadatos (`apiKeyConsoleURL`, `freeTierBadge`, `estimatedHourlyCostUSD`, `defaultFreeLimitMinutes`).
2. **`Audio/CloudSTTStreamingService.swift`:** Conecta el flujo PCM16 mono de 16 kHz al WebSocket o endpoint HTTP del proveedor.
3. **`Audio/SpeechPipelineCoordinator.swift` y `Views/StealthDiagnosticsHUD.swift`:** Actualiza los bloques `switch` exhaustivos y añade su etiqueta corta del HUD.
4. **Ejecuta las pruebas:**
   ```bash
   xcodebuild test -project PDFTakip.xcodeproj -scheme PDFTakip -destination 'platform=iOS Simulator,name=iPhone 16'
   ```
