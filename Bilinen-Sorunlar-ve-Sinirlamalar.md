# Bilinen Sorunlar ve Sınırlamalar

> 🌍 [Türkçe](Bilinen-Sorunlar-ve-Sinirlamalar) · [English](EN-Known-Issues-and-Limitations) · [Español](ES-Problemas-Conocidos-y-Limitaciones)

Şeffaf mühendislik yaklaşımı gereği t'Lectio'nun güncel sürümündeki platform sınırları ve bilinen kısıtları aşağıda özetlenmiştir:

| Alan | Sınırlama / Davranış | Geçici Çözüm veya Plan |
|------|---------------------|------------------------|
| **Apple Klasik STT (60 sn Sınırı)** | `SFSpeechRecognizer` oturumları iOS tarafından ~60 saniyede bir kesilir. | `SpeechRecognizerService` 50. saniyede otomatik sessiz oturum rotasyonu yapar; iOS 26/27 cihazlarda `SpeechAnalyzer` tercih edilir. |
| **Arayüz Dili** | Uygulama arayüzü şu an yalnızca **Türkçe**'dir (canlı konuşma takibi 7 dili destekler). | İlerleyen sürümde `Localizable.xcstrings` ile çok dilli arayüz planlanmaktadır. |
| **Ücretsiz Apple ID / Sideloadly** | Ücretsiz sertifikalar 7 gün geçerlidir ve App Group / Push entitlement desteklemez. | Tek hedefli PiP mimarisi ücretsiz imzayla uyumludur; Sideloadly Wi-Fi Automatic Refresh açılabilir. |
| **Taranmış (Görsel) PDF'ler** | Metin katmanı olmayan büyük PDF'lerde cihaz içi Vision OCR ilk açılışta süre alabilir. | OCR sonuçları belge bazlı önbelleklenir (`PDFExtractor`); ikinci açılış anlıktır. |
| **Aşırı Yankılı / Gürültülü Amfiler** | Çok düşük SNR (sinyal/gürültü) ortamlarında cihaz içi Apple STT doğruluğu düşebilir. | **Büyük Amfi Modu (900+ Kişi)** + Deepgram Nova-3 / Speechmatics / AssemblyAI gibi bulut motorları önerilir. |
| **Fiziksel Cihaz Doğrulaması** | iPhone 15 (iOS 27.0) üzerinde **18/19 senaryo** (25 dk arka plan/PiP, Siri, çağrı, Bluetooth kulaklık, Uçak Modu dönüşü, OCR, JSON yedek) doğrulandı; faturalı Google Cloud STT canlı akışı kartlı hesap gerektirir (#17 KISMI). | Güncel tablo `DEVICE_TEST_MATRIX.md` içinde takip edilir. |
