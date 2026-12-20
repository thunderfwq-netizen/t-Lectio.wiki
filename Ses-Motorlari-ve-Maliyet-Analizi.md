<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Speech-Engines-and-Cost-Analysis) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Motores-de-Voz-y-Analisis-de-Costes)

</div>

---
# 🎙️ Ses Motorları, Protokoller ve Maliyet Analizi

t'Lectio, **2 cihaz içi Apple motoru** ve **7 canlı bulut STT sağlayıcısını** tek bir birleşik koordinatör (`SpeechPipelineCoordinator`) altında toplar. Bulut bağlantısı koptuğunda oturum kesilmez; otomatik olarak **Apple Speech** yedek motoruna geçilir.

## 📊 9 Motorun Teknik ve Ekonomik Karşılaştırması

| Motor | Akış Protokolü | Ücretsiz Kredi / Kota | Kredi Sonrası Tahmini Tarife | 100 Saat Ders Maliyeti (Kredi Sonrası) | En Güçlü Kullanım Senaryosu |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Apple Yeni Nesil (iOS 26/27)** | Cihaz içi (`SpeechAnalyzer`) | Sınırsız ücretsiz | $0,00 / saat | **$0** | İnternetsiz dersler, tam gizlilik |
| **Apple Klasik (iOS 16+)** | Cihaz içi (`SFSpeechRecognizer`) | Sınırsız ücretsiz | $0,00 / saat | **$0** | Geniş iOS uyumluluğu, çevrimdışı |
| **Deepgram Nova-3 (Pro)** | Gerçek zamanlı WebSocket | $200 tek seferlik (~690 saat) | ~$0,29 / saat | **~$29** | En düşük gecikme + PDF `keyterm` desteği |
| **Speechmatics (Linden/Melia)** | Gerçek zamanlı WebSocket (AB) | $100 tek seferlik (~330–500 saat) | ~$0,25 / saat | **~$25** | Ağır aksanlar, yankılı ve gürültülü sınıflar |
| **AssemblyAI (3.7 Realtime)** | Gerçek zamanlı WebSocket | $50 tek seferlik (~166 saat, kartsız) | ~$0,30 / saat | **~$30** | Kredi kartı vermeden hızlı bulut denemesi |
| **Gladia (AB Sunucu)** | HTTP Init → V2 WebSocket (AB) | €50 ücretsiz (~73–130 saat) | ~$0,42 / saat | **~$42** | AB veri yerleşimi ve akıcı çoklu dil |
| **Google Cloud STT** | Parçalı HTTP (`LINEAR16`) | Aylık 60 dk + $300 (~312 saat) | ~$0,96 / saat | **~$96** | Mevcut Google Cloud kredisi olanlar |
| **Azure AI Speech** | Parçalı WAV HTTP (Bölge seçmeli) | Aylık 5 saat ücretsiz (F0) | ~$1,00 / saat | **~$100** | Ayda 5 saatten az düzenli ücretsiz kullanım |
| **ElevenLabs Scribe** | Gerçek zamanlı WebSocket | Aylık 10.000 kredi (~25–30 dk/ay) | ~$0,22 / saat | **~$22** | Yüksek doğruluk + uygulama içi canlı bakiye sorgusu |

> **Önemli Strateji Notu:** Sadece tek seferlik ücretsiz kredileri sırayla kullansan bile (Deepgram ~690s + Speechmatics ~400s + AssemblyAI ~166s + Gladia ~100s + Google Cloud ~312s) **1.600 saatin üzerinde** ücretsiz bulut dinleme süresi elde edersin.

---

## 🔑 Tek Motor Odaklı Kolay Anahtar Girişi

**Ayarlar → Bağlantılar, Anahtarlar ve Demo** ekranı sade tutulmuştur:
- Ekranda **yalnızca o an seçili olan ses motorunun** anahtar alanı, 1 satırlık anahtar alma yolu ve **Resmi Anahtar Sayfasını Aç** bağlantısı görünür.
- **Yapıştır** düğmesi panodaki anahtarı tek dokunuşla alana aktarır; **Kaydet** anahtarı doğrudan şifreli **iOS Keychain**'e yazar.
- **Azure AI Speech** seçildiğinde ek olarak **Azure Bölge** alanı (varsayılan `westeurope`) otomatik açılır.

---

## 💳 Canlı Kullanım ve Harcama Limiti (`CloudSTTUsageStore.swift`)

Her bulut motoru için bağımsız bir kullanım sayacı tutulur:
1. Dinleme aktifken her saniye seçili motorun süresine işlenir ve tahmini `$` harcaması anlık güncellenir.
2. **Harcama Uyarı Limiti** adımından `$5` aralıklarla özel tavan belirleyebilir veya `0` bırakarak ücretsiz kota çubuğunu takip edebilirsin.
3. **ElevenLabs Scribe** için **Canlı Krediyi Sorgula** düğmesi `/v1/user/subscription` uç noktasından gerçek kalan kredi ve dakika bilgisini canlı çeker; diğer tüm motorlarda resmi **Fatura / Kota Paneli** tek dokunuşla açılır.
