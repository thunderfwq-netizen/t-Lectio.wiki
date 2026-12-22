<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Speech-Engines-and-Cost-Analysis) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Motores-de-Voz-y-Analisis-de-Costes)

</div>

---
# 🎙️ Ses Motorları, Protokoller ve Maliyet Analizi

> [!IMPORTANT]
> Yenilenen **Ayarlar → Servisler ve API** ekranında üstte 3 kartlı **Bağlantı Durumu** özeti (Ses Motoru, Kelime AI, Sıra AI), seçili bulut STT motorunun Keychain kartı ve açılır **Google Gemini / Groq / Cloudflare Workers AI** sağlayıcı kartları ile **Groq → Cloudflare → Gemini** canlı yedekleme zinciri yer alır.

## 📊 9 Motorun Teknik ve Ekonomik Karşılaştırması

| Motor | Protokol | Ücretsiz Kota / Kredi | Kredi Sonrası Tarife | 100 Saat Ders Maliyeti | Öne Çıkan Güç |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Apple Yeni Nesil** | Cihaz içi (`SpeechAnalyzer`) | Sınırsız ücretsiz | $0,00 / saat | **$0** | İnternetsiz, sıfır gecikme, tam gizlilik |
| **Apple Klasik** | Cihaz içi (`SFSpeechRecognizer`) | Sınırsız ücretsiz | $0,00 / saat | **$0** | Geniş iOS uyumluluğu |
| **Deepgram Nova-3** | Gerçek zamanlı WebSocket | $200 (~690 saat) | ~$0,29 / saat | **~$29** | En düşük gecikme + PDF `keyterm` desteği |
| **Speechmatics** | Gerçek zamanlı WebSocket (AB) | $100 (~330–500 saat) | ~$0,25 / saat | **~$25** | Ağır aksanlar ve yankılı salon doğruluğu |
| **AssemblyAI 3.7** | Gerçek zamanlı WebSocket | $50 (~166 saat, kartsız) | ~$0,30 / saat | **~$30** | Kredi kartı istemeden hızlı kurulum |
| **Gladia (AB)** | HTTP Init → V2 WebSocket | €50 (~73–130 saat) | ~$0,42 / saat | **~$42** | AB veri yerleşimi ve akıcı çoklu dil |
| **Google Cloud STT** | Parçalı HTTP (`LINEAR16`) | 60 dk/ay + $300 (~312 saat) | ~$0,96 / saat | **~$96** | Mevcut GCP kredisi olanlar için |
| **Azure AI Speech** | Parçalı WAV HTTP (Bölge) | Aylık 5 saat (F0) | ~$1,00 / saat | **~$100** | Her ay yenilenen ücretsiz kota |
| **ElevenLabs Scribe** | Gerçek zamanlı WebSocket | 10.000 kredi/ay (~25–30 dk) | ~$0,22 / saat | **~$22** | Uygulama içi canlı bakiye sorgusu |

> [!TIP]
> Yalnızca tek seferlik ücretsiz kredileri sırayla kullanmak bile **1.600 saatin üzerinde** ücretsiz canlı bulut transkripsiyon sağlar.

## 💳 Canlı Kullanım ve Harcama Limiti (`CloudSTTUsageStore.swift`)

- Her bulut motoru için dinleme süresi saniye saniye kaydedilir ve saatlik tarifeyle tahmini `$` harcama anlık hesaplanır.
- **Harcama Uyarı Limiti** adımından `$5` aralıklarla özel tavan koyabilir veya `0` bırakarak ücretsiz kota çubuğunu izleyebilirsin.
- **ElevenLabs Scribe** için **Canlı Krediyi Sorgula** düğmesi `/v1/user/subscription` üzerinden gerçek kalan krediyi çeker; diğer tüm motorlarda tek dokunuşla resmi **Fatura / Kota Paneli** açılır.

---
> **Son güncelleme:** Aralık 2026 — Fiyatlar sağlayıcılar tarafından değiştirilebilir; güncel tarifeler için resmi fiyat sayfalarını kontrol edin:
> [Deepgram](https://deepgram.com/pricing) · [Speechmatics](https://www.speechmatics.com/pricing) · [AssemblyAI](https://www.assemblyai.com/pricing) · [Google Cloud STT](https://cloud.google.com/speech-to-text/pricing) · [Gladia](https://www.gladia.io/pricing) · [Azure AI Speech](https://azure.microsoft.com/pricing/details/cognitive-services/speech-services/) · [ElevenLabs](https://elevenlabs.io/pricing)
