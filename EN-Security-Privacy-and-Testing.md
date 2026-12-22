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

## 🧪 15 Unit Test Suites + UI Automation & Physical Device Matrix

| Category | Suites |
| :--- | :--- |
| **Matching & Language** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` |
| **Real-Time Tracking** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` |
| **Audio, Network & Resilience** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests`, `PartialGuardAndCloudSTTTests` |
| **App & Persistence** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests`, `PDFExtractorTests` |
| **UI Automation** | `PDFTakipUITests` |

- **Physical Hardware Verification (iPhone 15 · iOS 27.0 · Dec 22, 2026):** **18/19 PASSED, 1 PARTIAL** in `DEVICE_TEST_MATRIX.md` (#17 billed Google Cloud stream requires a card-enabled account; Deepgram EU live stream and Google Cloud 403 → on-device auto-fallback verified).
- **CI/CD Quality Gate:** `.github/workflows/build-ios.yml` + `codeql.yml` enforce zero `try!`/`as!`, zero hardcoded keys, full unit tests, and automated unsigned `.ipa` builds on every push and PR.
