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

## 🧪 15 Birim Test Paketi + UI Otomasyonu & Fiziksel Cihaz Matrisi

| Kategori | Test Paketleri |
| :--- | :--- |
| **Eşleştirme & Dil** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` |
| **Gerçek Zamanlı Takip** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` |
| **Ses, Ağ & Dayanıklılık** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests`, `PartialGuardAndCloudSTTTests` |
| **Uygulama & Kalıcılık** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests`, `PDFExtractorTests` |
| **UI Otomasyonu** | `PDFTakipUITests` |

- **Fiziksel Cihaz Doğrulaması (iPhone 15 · iOS 27.0 · 22 Aralık 2026):** `DEVICE_TEST_MATRIX.md` üzerindeki **18/19 senaryo GEÇTİ, 1 senaryo KISMI** (#17 faturalı Google Cloud akışı kart gerektirir; Deepgram EU canlı akışı ve Google Cloud 403 → Cihaz İçi otomatik fallback doğrulandı).
- **CI/CD Kalite Kapısı:** `.github/workflows/build-ios.yml` + `codeql.yml` her push ve PR'da projeyi derler, `try!`/`as!` ve sabit API anahtarı taraması yapar, birim testlerini çalıştırır ve imzasız `.ipa` üretir.
