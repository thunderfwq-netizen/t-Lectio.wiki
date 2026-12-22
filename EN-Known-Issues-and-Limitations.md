# Known Issues & Limitations

> 🌍 [Türkçe](Bilinen-Sorunlar-ve-Sinirlamalar) · [English](EN-Known-Issues-and-Limitations) · [Español](ES-Problemas-Conocidos-y-Limitaciones)

For full transparency, current platform constraints and known limitations in t'Lectio are documented below:

| Area | Limitation / Behavior | Mitigation / Roadmap |
|------|----------------------|----------------------|
| **Classic Apple STT (60s Cap)** | `SFSpeechRecognizer` sessions are terminated by iOS around ~60 seconds. | `SpeechRecognizerService` performs seamless rotation at ~50s; iOS 26/27 devices prefer `SpeechAnalyzer`. |
| **UI Localization** | App UI is currently **Turkish-only** (live speech tracking supports 7 languages). | Gradual `Localizable.xcstrings` localization is planned. |
| **Free Apple ID / Sideloadly** | Free signing expires every 7 days and disallows paid App Groups / Push entitlements. | Single-target PiP works cleanly with free signing; enable Sideloadly Wi-Fi Automatic Refresh. |
| **Scanned (Image-Only) PDFs** | Large scanned PDFs require on-device Vision OCR on first import. | OCR tokens are cached locally per document (`PDFExtractor`) for instant subsequent opens. |
| **High-Reverb / Noisy Halls** | On-device Apple STT accuracy drops under extreme SNR conditions. | Use **Amphitheater Mode (900+)** with a cloud streaming engine (Deepgram Nova-3, Speechmatics, AssemblyAI). |
| **Physical Hardware Validation** | **18/19 scenarios** verified on physical iPhone 15 (iOS 27.0), including 25-min background PiP, Siri, phone calls, Bluetooth headset switching, Airplane Mode recovery, OCR, and JSON backup; billed Google Cloud STT live stream requires a card-enabled account (#17 PARTIAL). | Tracked transparently in `DEVICE_TEST_MATRIX.md`. |
