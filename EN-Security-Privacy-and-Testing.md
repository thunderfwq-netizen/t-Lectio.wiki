<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Guvenlik-Gizlilik-ve-Test-Mimarisi) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Seguridad-Privacidad-y-Pruebas)

</div>

---
# 🔒 Security, Privacy & Testing Architecture

## 🛡️ Keychain & Privacy Model (`KeychainHelper.swift`)

- **Zero Hardcoded Secrets:** API keys are never stored in source code, `Info.plist`, or JSON backups.
- **Safe Upsert (`upsertSecret`):** Uses `SecItemUpdate` first and falls back to `SecItemAdd` so a write failure never wipes an existing valid key.
- **Device-Only Isolation:** Stored with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` and `kSecAttrSynchronizable = false`.
- **Offline-First:** Apple on-device STT and the iOS system dictionary work completely offline; `PrivacyInfo.xcprivacy` declares all data usage transparently.

## 🧪 13 Unit Test Suites + UI Automation

| Category | Test Suites | Verified Guarantees |
| :--- | :--- | :--- |
| **Matching & Language** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` | Normalization, phonetic similarity, bigrams, stop-word guards |
| **Real-Time Tracking** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` | Long-doc drift, wide resync, rapid jumps, off-text recovery |
| **Audio, Network & Resilience** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests` | WebSocket reconnect, backpressure, PiP lifecycle |
| **App & Persistence** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests` | Codable backward compatibility, JSON backup/restore, vocabulary |
| **UI Automation** | `PDFTakipUITests` | Core views, settings, stealth telemetry HUD identifiers |
