<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Guvenlik-Gizlilik-ve-Test-Mimarisi) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Security-Privacy-and-Testing) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🔒 Seguridad, Privacidad y Arquitectura de Pruebas

## 🛡️ Modelo de Seguridad y Keychain (`KeychainHelper.swift`)

- **Cero Secretos Incrustados:** Ninguna clave API se guarda en el código fuente, `Info.plist` ni respaldos JSON.
- **Actualización Segura (`upsertSecret`):** Intenta `SecItemUpdate` antes de `SecItemAdd`, evitando borrar una clave válida ante errores de escritura.
- **Aislamiento Local:** Almacenamiento con `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` y `kSecAttrSynchronizable = false`.
- **Privacidad Offline-First:** El motor local de Apple y el diccionario de iOS funcionan sin conexión; `PrivacyInfo.xcprivacy` declara de forma transparente todo flujo de datos.

## 🧪 13 Suites de Pruebas Unitarias + Automatización UI

| Categoría | Suites de Pruebas | Garantías Verificadas |
| :--- | :--- | :--- |
| **Emparejamiento e Idioma** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` | Normalización, distancia fonética, bigramas y control de palabras vacías |
| **Seguimiento en Vivo** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` | Deriva en documentos largos, resincronización amplia y retorno tras digresiones |
| **Audio, Red y Resiliencia** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests` | Reconexión WebSocket, contrapresión (*backpressure*) y ciclo de vida PiP |
| **App y Persistencia** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests` | Compatibilidad Codable, respaldo/restauración JSON y vocabulario |
| **Automatización UI** | `PDFTakipUITests` | Pantallas principales, ajustes e identificadores del HUD de telemetría |
