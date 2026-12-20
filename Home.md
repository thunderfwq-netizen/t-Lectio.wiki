<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Home) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Home)

</div>

---
# t'Lectio Teknik Dokümantasyon ve Wiki

**t'Lectio**, üniversite dersleri, 900+ kişilik amfiler, seminerler ve uzun akademik PDF okumaları için geliştirilmiş; gerçek zamanlı ses tanıma, fonetik hizalama, termal duyarlı OCR ve arka plan sıra uyarısı sunan yerel bir iOS (SwiftUI / iOS 18+) uygulamasıdır.

## 📚 Rehber Haritası

| Bölüm | Kapsam |
| :--- | :--- |
| **[🧭 Mimari ve Ses DSP Analizi](Mimari-ve-Ses-DSP-Analizi)** | 4 aşamalı Biquad/AGC sınıf sesi işleme, `WordMatcherEngine` durum makinesi, termal duyarlı Vision OCR ve sıfır-annotation `CALayer` PDF çizimi |
| **[🎙️ Ses Motorları ve Maliyet Analizi](Ses-Motorlari-ve-Maliyet-Analizi)** | 9 ses motorunun protokol, gecikme, ücretsiz kota ve 100 saatlik ders maliyeti karşılaştırması + canlı kota/harcama takibi |
| **[🏛️ Büyük Amfi Modu ve Tolerans](Buyuk-Amfi-Modu-ve-Tolerans)** | 900+ kişilik yankılı salonlar için akustik tasarım, ayar yedeği/geri yükleme mimarisi, 10 sn/36 kelimelik tetik tamponu ve tolerans çubukları |
| **[🔒 Güvenlik, Gizlilik ve Test Mimarisi](Guvenlik-Gizlilik-ve-Test-Mimarisi)** | `iOS Keychain` güvenlik modeli, çevrimdışı öncelikli veri akışı, 13 birim + UI test paketi ve GitHub Actions + CodeQL boru hattı |
| **[🛠️ Sorun Giderme ve SSS](Sorun-Giderme-ve-SSS)** | Taranmış PDF'ler, arka plan Küçük Kart (PiP), bağlantı kopması kurtarma ve sık sorulan sorular |

## ⚡ Mimari Özet (Kod Tabanı Ölçeği)

| Katman | Modül Sayısı | Temel Bileşenler |
| :--- | :---: | :--- |
| **Ses & Akış (`Audio/`)** | 8 dosya | `ClassroomAudioProcessor`, `SpeechPipelineCoordinator`, `DeepgramWebSocketService`, `CloudSTTStreamingService`, `PiPMiniCardManager` |
| **Çekirdek & Analitik (`Core/`)** | 14 dosya | `WordMatcherEngine` (799 satır), `PDFExtractor` (605 satır), `LearningIntelligenceStore`, `SpeechArticulationEngine`, `VisionOCRService`, `CloudSTTUsageStore` |
| **Durum & Görünüm (`ViewModels/` + `Views/`)** | 16 dosya | `ReaderViewModel` (+3 modüler eklenti), `PDFKitContainerView`, `SettingsSheet`, `LearningIntelligenceView`, `StealthDiagnosticsHUD` |
| **Test & Kalite (`PDFTakipTests/` + `UITests`)** | 14 paket | 13 kapsamlı birim/dayanıklılık test paketi + uçtan uca UI otomasyonu |
