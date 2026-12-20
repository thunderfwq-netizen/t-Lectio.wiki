# 🎙️ Ses Motorları ve API Anahtarları

t'Lectio, **2 cihaz içi Apple motoru** ve **7 canlı bulut STT motoru** ile çalışır. Ayarlar → **Bağlantılar, Anahtarlar ve Demo** ekranında yalnızca o an seçili olan ses motorunun anahtar girişi ve harcama limiti gösterilir.

## Motor Karşılaştırması ve Ücretsiz Kotalar

| Motor | Ücretsiz Kota / Kredi | Yaklaşık Süre | Anahtar Alma Sayfası |
| :--- | :--- | :--- | :--- |
| **Apple Yeni Nesil / Klasik** | Sınırsız (Cihaz içi) | Sınırsız | Anahtar gerekmez |
| **Deepgram Nova-3 (Pro)** | $200 tek seferlik kredi | ~690 saat | [console.deepgram.com](https://console.deepgram.com/) |
| **Speechmatics (Linden/Melia)** | $100 tek seferlik kredi | ~330–500 saat | [portal.speechmatics.com](https://portal.speechmatics.com/) |
| **AssemblyAI (3.7 Realtime)** | $50 tek seferlik kredi (kartsız) | ~166 saat | [assemblyai.com/app](https://www.assemblyai.com/app) |
| **Google Cloud STT** | Aylık 60 dk + yeni hesap $300 | ~312 saat | [console.cloud.google.com](https://console.cloud.google.com/apis/credentials) |
| **Gladia (AB Sunucu)** | €50 ücretsiz kredi | ~73–130 saat | [app.gladia.io](https://app.gladia.io/) |
| **Azure AI Speech** | Aylık 5 saat ücretsiz (F0) | Her ay 5 saat | [portal.azure.com](https://portal.azure.com/) |
| **ElevenLabs Scribe** | Aylık 10.000 kredi | ~25–30 dk/ay | [elevenlabs.io](https://elevenlabs.io/app/settings/api-keys) |

## Anahtar Nasıl Eklenir?

1. **Ayarlar → Bağlantılar, Anahtarlar ve Demo** ekranını aç.
2. Üstteki **Aktif Ses Motoru** listesinden kullanmak istediğin motoru seç.
3. **Resmi Anahtar Sayfasını Aç** bağlantısına dokunup API anahtarını kopyala.
4. Uygulamaya dönüp **Yapıştır → Kaydet**'e dokun (anahtar yalnızca şifreli **iOS Keychain** kasasında saklanır).
5. **Azure AI Speech** kullanıyorsan anahtarla birlikte bölge kodunu da gir (ör. `westeurope`).

## Harcama Limiti ve Kota Takibi

- Bulut motoruyla dinleme yaparken geçen süre saniye saniye ölçülür ve seçili motorun saatlik tarifesine göre tahmini `$` maliyeti hesaplanır.
- **Harcama Uyarı Limiti** adımından kendine özel dolar limiti belirleyebilir veya `0` bırakarak ücretsiz kota sınırını takip edebilirsin.
- **ElevenLabs Scribe** için **Canlı Krediyi Sorgula** düğmesi kalan krediyi doğrudan API üzerinden çeker; diğer tüm motorlarda tek dokunuşla resmi **Fatura / Kota Paneli** açılır.
