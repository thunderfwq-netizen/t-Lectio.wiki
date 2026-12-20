<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Security-Privacy-and-Testing) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Seguridad-Privacidad-y-Pruebas)

</div>

---
# 🔒 Güvenlik, Gizlilik ve Test Mimarisi

## 🛡️ Güvenlik ve Keychain Modeli (`KeychainHelper.swift`)

- **Sıfır Gömülü Sır:** Hiçbir API anahtarı kaynak koda, `Info.plist` dosyasına veya JSON yedeklerine yazılmaz.
- **Güvenli Güncelleme (`upsertSecret`):** Önce `SecItemUpdate`, kayıt yoksa `SecItemAdd` çağrılır; yazım hatasında mevcut çalışan anahtar asla silinmez.
- **Cihaz İçi İzolasyon:** Tüm anahtarlar `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` ve `kSecAttrSynchronizable = false` ile saklanır (iCloud'a veya başka cihazlara sızmaz).
- **Şeffaf Veri Akışı:** Apple Cihaz İçi motoru ve sistem sözlüğü %100 çevrimdışı çalışır. Gemini API yalnızca kullanıcı açtığında seçili kelime ve cümle bağlamını gönderir (`PrivacyInfo.xcprivacy` eksiksizdir).

---

## 🧪 13 Birim Test Paketi + UI Otomasyonu

| Test Kategorisi | Paketler | Doğrulanan Kritik Davranışlar |
| :--- | :--- | :--- |
| **Eşleştirme & Dil** | `WordMatcherEngineTests`, `TextNormalizerTests`, `SpeechToleranceTests` | Türkçe/İngilizce normalizasyon, fonetik mesafe, bigram, stop-word kilidi |
| **Gerçek Zamanlı Takip** | `RealTimeTrackingQATests`, `TwentyLevelMatrixAndDominoTests`, `EkstremAndTransitionTests` | Uzun belge kayması, geniş resync, hızlı geçişler, metin dışı konuşma dönüşü |
| **Ses, Ağ & Dayanıklılık** | `AudioAndPiPTests`, `DeepgramReconnectTests`, `CriticalReliabilityAndBackpressureTests` | WebSocket yeniden bağlanma, geri basınç (backpressure), PiP yaşam döngüsü |
| **Uygulama & Kalıcılık** | `CoreReliabilityTests`, `ReaderViewModelTests`, `LearningIntelligenceTests`, `PersistenceAndVocabTests` | Codable geriye dönük uyumluluk, JSON yedekleme/geri yükleme, kelime defteri |
| **UI Otomasyonu** | `PDFTakipUITests` | Ana ekran, kütüphane, ayarlar, gizli telemetri HUD erişilebilirlik kimlikleri |

## ⚙️ CI/CD ve Statik Analiz

- **`.github/workflows/build-ios.yml`:** Her `push` ve `pull_request` adımında `XcodeGen` ile projeyi üretir, testleri çalıştırır ve dağıtıma hazır imzasız `.ipa` paketini üretir.
- **`.github/workflows/codeql.yml`:** Swift kod tabanında otomatik statik güvenlik taraması yürütür.
- **`.swiftformat` & `.swiftlint.yml`:** Kod stili ve tutarlılık kurallarını korur.
