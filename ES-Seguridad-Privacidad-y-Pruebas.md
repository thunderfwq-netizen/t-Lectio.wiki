<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Guvenlik-Gizlilik-ve-Test-Mimarisi) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Security-Privacy-and-Testing) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🔒 Seguridad, Privacidad y Arquitectura de Pruebas

> [!CAUTION]
> Ninguna clave API se incrusta jamás en el código fuente, `Info.plist` ni en copias de seguridad JSON.

## 🛡️ Aislamiento en iOS Keychain (`KeychainHelper.swift`)

- **Actualización Atómica (`upsertSecret`):** Ejecuta `SecItemUpdate` antes de `SecItemAdd` para no perder claves válidas ante fallos de escritura.
- **Solo en el Dispositivo:** `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` y `kSecAttrSynchronizable = false`.
- **Manifiesto de Privacidad:** `PrivacyInfo.xcprivacy` declara de forma transparente todo uso de almacenamiento local y red.

## 🧪 15 Suites de Pruebas Unitarias + UI y Matriz en Hardware Real

| Categoría | Suites |
| :--- | :--- |
| **Emparejamiento e Idioma** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` |
| **Seguimiento en Vivo** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` |
| **Audio, Red y Resiliencia** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests`, `PartialGuardAndCloudSTTTests` |
| **App y Persistencia** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests`, `PDFExtractorTests` |
| **Automatización UI** | `PDFTakipUITests` |

- **Verificación en iPhone Físico (iPhone 15 · iOS 27.0 · 22 dic. 2026):** **18/19 APROBADO, 1 PARCIAL** en `DEVICE_TEST_MATRIX.md` (#17 el flujo de pago de Google Cloud requiere tarjeta; Deepgram UE en vivo y respaldo local automático ante 403 verificados).
- **Puerta de Calidad CI/CD:** `.github/workflows/build-ios.yml` + `codeql.yml` validan cero `try!`/`as!`, cero claves incrustadas, pruebas unitarias y generación de `.ipa` sin firmar en cada push y PR.
