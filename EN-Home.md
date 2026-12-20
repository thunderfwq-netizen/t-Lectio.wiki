<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Home) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Home)

</div>

---
# t'Lectio Technical Documentation & Wiki

**t'Lectio** is a native iOS (SwiftUI / iOS 18+) real-time voice-driven PDF reading assistant built for university lectures, 900+ seat amphitheaters, seminars, and long academic reading sessions — featuring live speech alignment, thermal-aware OCR, and background turn alerts.

## 📚 Documentation Map

| Guide | What's Inside |
| :--- | :--- |
| **[🧭 Architecture & Audio DSP](EN-Architecture-and-Audio-DSP)** | 4-stage Biquad/AGC classroom audio DSP, `WordMatcherEngine` state machine, thermal-adaptive Vision OCR, and zero-annotation `CALayer` PDF rendering |
| **[🎙️ Speech Engines & Cost Analysis](EN-Speech-Engines-and-Cost-Analysis)** | Deep comparison of all 9 STT engines (protocols, free credits, 100-hour lecture cost) + single-engine key UX and live spend tracking |
| **[🏛️ Amphitheater Mode & Tolerance](EN-Amphitheater-Mode-and-Tolerance)** | Acoustic design for 900+ seat halls, snapshot/restore mode architecture, 10s/36-word phonetic trigger buffer, and tolerance sliders |
| **[🔒 Security, Privacy & Testing](EN-Security-Privacy-and-Testing)** | `iOS Keychain` security model, offline-first data flow, 13 unit test suites + UI tests, and GitHub Actions + CodeQL pipeline |
| **[🛠️ Troubleshooting & FAQ](EN-Troubleshooting-and-FAQ)** | Scanned PDFs (OCR), background Mini Card (PiP), disconnect auto-fallback, and common questions |

## ⚡ Codebase Architecture at a Glance

| Layer | Files | Core Components |
| :--- | :---: | :--- |
| **Audio & Streaming (`Audio/`)** | 8 files | `ClassroomAudioProcessor`, `SpeechPipelineCoordinator`, `DeepgramWebSocketService`, `CloudSTTStreamingService`, `PiPMiniCardManager` |
| **Core & Analytics (`Core/`)** | 14 files | `WordMatcherEngine` (799 lines), `PDFExtractor` (605 lines), `LearningIntelligenceStore`, `SpeechArticulationEngine`, `VisionOCRService`, `CloudSTTUsageStore` |
| **State & UI (`ViewModels/` + `Views/`)** | 16 files | `ReaderViewModel` (+3 modular extensions), `PDFKitContainerView`, `SettingsSheet`, `LearningIntelligenceView`, `StealthDiagnosticsHUD` |
| **Quality & Tests (`PDFTakipTests/` + `UITests`)** | 14 suites | 13 comprehensive unit & reliability test suites + end-to-end UI automation |
