<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Developer-and-Contributor-Guide) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Guia-de-Desarrollo-y-Contribucion)

</div>

---
# 👨‍💻 Geliştirici ve Katkı Rehberi

## 🚀 Yerel Geliştirme Ortamı

```bash
# 1. XcodeGen kur (macOS)
brew install xcodegen

# 2. Depoyu klonla ve Xcode projesini üret
git clone https://github.com/thunderfwq-netizen/t-Lectio.git
cd t-Lectio
xcodegen generate
open PDFTakip.xcodeproj
```

> [!NOTE]
> `project.yml`, `PDFTakip/` klasörünü otomatik tarar (`excludes: ["Resources/Info.plist"]`). Yeni bir Swift dosyası eklediğinde yalnızca `xcodegen generate` çalıştırman yeterlidir.

## 🧩 Yeni Bir Bulut STT Motoru Nasıl Eklenir?

1. **`Models/ReadingSessionModels.swift`:** `STTEngineMode` enum'una yeni case ve meta verilerini (`apiKeyConsoleURL`, `freeTierBadge`, `estimatedHourlyCostUSD`, `defaultFreeLimitMinutes`) ekle.
2. **`Audio/CloudSTTStreamingService.swift`:** 16 kHz mono PCM16 akışını yeni sağlayıcının WebSocket veya HTTP uç noktasına bağla.
3. **`Audio/SpeechPipelineCoordinator.swift` & `Views/StealthDiagnosticsHUD.swift`:** Exhaustive `switch` bloklarına yeni motoru ve kısa HUD etiketini ekle.
4. **Testleri Çalıştır:**
   ```bash
   xcodebuild test -project PDFTakip.xcodeproj -scheme PDFTakip -destination 'platform=iOS Simulator,name=iPhone 16'
   ```

## 🕵️ Gizli Telemetri HUD (`StealthDiagnosticsHUD.swift`)

Üst çubuktaki gizli tetikleyiciye **5 kez dokunarak** açılan sürüklenebilir geliştirici şeridi anlık **RAM (MB)**, **FPS**, **Frame Hitch**, **Termal Durum**, **Aktif Motor Kısaltması** ve **Eşleşme Gecikmesi (ms)** verilerini gösterir ve tek dokunuşla JSON olarak panoya kopyalar.
