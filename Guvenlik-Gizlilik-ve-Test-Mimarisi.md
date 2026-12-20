<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Security-Privacy-and-Testing) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Seguridad-Privacidad-y-Pruebas)

</div>

---
# 🔒 Güvenlik, Gizlilik ve Test Mimarisi

> [!CAUTION]
> API anahtarları hiçbir zaman kaynak koda, `Info.plist` dosyasına veya dışa aktarılan JSON yedeklerine yazılmaz.

## 🛡️ iOS Keychain Güvenlik Modeli (`KeychainHelper.swift`)

- **Güvenli Güncelleme (`upsertSecret`):** Önce `SecItemUpdate`, yoksa `SecItemAdd` çağırır; yazım hatasında mevcut geçerli anahtar silinmez.
- **Cihaz İzolasyonu:** `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` + `kSecAttrSynchronizable = false` ile iCloud'a veya başka cihazlara senkronize edilmez.
- **Gizlilik Bildirimi:** `PrivacyInfo.xcprivacy` tüm yerel depolama ve ağ kullanımlarını eksiksiz beyan eder.

## 🧪 13 Birim Test Paketi + UI Otomasyonu

| Kategori | Test Paketleri |
| :--- | :--- |
| **Eşleştirme & Dil** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` |
| **Gerçek Zamanlı Takip** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` |
| **Ses, Ağ & Dayanıklılık** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests` |
| **Uygulama & Kalıcılık** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests` |
| **UI Otomasyonu** | `PDFTakipUITests` |

CI/CD boru hattı (`.github/workflows/build-ios.yml` + `codeql.yml`) her push ve PR'da projeyi derler, testleri çalıştırır, statik güvenlik taraması yapar ve imzasız `.ipa` üretir.
