<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Guvenlik-Gizlilik-ve-Test-Mimarisi) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Seguridad-Privacidad-y-Pruebas)

</div>

---
# 🔒 Security, Privacy & Testing Architecture

> [!CAUTION]
> API keys are never embedded in source code, `Info.plist`, or exported JSON backups.

## 🛡️ iOS Keychain Isolation (`KeychainHelper.swift`)

- **Atomic Upsert (`upsertSecret`):** Calls `SecItemUpdate` before `SecItemAdd` so failed writes never erase an existing working key.
- **Device-Only Storage:** Stored with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` and `kSecAttrSynchronizable = false`.
- **Privacy Manifest:** `PrivacyInfo.xcprivacy` transparently declares all local storage and network behavior.

## 🧪 13 Unit Test Suites + UI Automation

| Category | Suites |
| :--- | :--- |
| **Matching & Language** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` |
| **Real-Time Tracking** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` |
| **Audio, Network & Resilience** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests` |
| **App & Persistence** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests` |
| **UI Automation** | `PDFTakipUITests` |
