# Performans ve Ölçüm Metodolojisi

> 🌍 [Türkçe](Performans-ve-Olcum-Metodolojisi) · [English](EN-Performance-and-Benchmarks) · [Español](ES-Rendimiento-y-Metricas)

t'Lectio, performans iddialarını tahmine değil uygulama içi gerçek zamanlı telemetriye dayandırır.

## Yerleşik Canlı Telemetri (`StealthDiagnosticsHUD` + `LiveDiagnosticsMonitor`)
Ayarlar ekranındaki sürüm satırına **5 kez dokunarak** açılan gizli teşhis şeridi, gerçek iPhone üzerinde şu metrikleri anlık ölçer ve JSON olarak kopyalar:
- **RAM (`phys_footprint`):** Anlık bellek, oturum pik değeri ve başlangıç farkı (`+MB`).
- **Kare Hızı ve Hitch:** `CADisplayLink` tabanlı FPS, takılma (`hitch`) sayısı ve maksimum kare süresi (`ms`). ProMotion (120 Hz) cihazlarda düşük güç veya yüksek ısıda otomatik 30–60 Hz adaptif hız kısma uygulanır.
- **Termal ve Güç Durumu:** `ProcessInfo.thermalState` (`Normal`, `Ilık`, `Sıcak`, `Kritik`) ve Düşük Güç Modu.
- **İki Katmanlı Gecikme Ölçümü:**
  - `Eşl (ms)`: `WordMatcherEngine.averageMatchLatencyMs` (saf metin eşleştirme algoritması süresi).
  - `UI (ms)`: `ReaderViewModel.averagePipelineLatencyMs` (transkript girişinden PDF/PiP vurgu güncellemesine kadar ana iş parçacığı boru hattı süresi).

## Fiziksel iPhone Ölçüm Şablonu (Gerçek Cihaz Doğrulaması)
> Aşağıdaki tablo fiziksel iPhone üzerinde 30–60 dakikalık gerçek oturum kayıtlarıyla doldurulmak üzere hazırlanmıştır (sentetik/tahmini değer içermez).

| Senaryo | Cihaz / iOS | Eşl (ms) | UI (ms) | Pik RAM (MB) | Ortalama FPS / Hitch | 30 dk Pil Düşüşü | Termal Durum |
|---------|-------------|----------|---------|--------------|----------------------|------------------|--------------|
| 10 syf PDF + Apple Cihaz İçi | *(Test bekleniyor)* | — | — | — | — | — | — |
| 120 syf PDF + Deepgram Nova-3 | *(Test bekleniyor)* | — | — | — | — | — | — |
| Büyük Amfi Modu + PiP Arka Plan | *(Test bekleniyor)* | — | — | — | — | — | — |

## Fiziksel Cihaz Ölçüm Sonuçları — iPhone 15 (`iPhone15,4`)

20 Aralık 2026 tarihinde **iPhone 15 (`iPhone15,4`, iOS 27.0, 5 GB RAM, 60 Hz)** üzerinde yerleşik Gizli Cihaz Test Paketi ve 316 sayfalık (99.471 kelimelik / 19.194 cümlelik) Türkçe roman PDF'i ile gerçekleştirilen doğrulama sonuçları:

| Test / Senaryo | Ölçülen Sonuç | Durum |
| :--- | :--- | :--- |
| 500 Kelime Sıralı Eşleştirme | `500/500` · Ort **`0,011 ms`** · P95 **`0,015 ms`** | Geçti |
| 22 Bozuk / Aksanlı / TR-EN Testi | **`22/22`** yakalandı (Maksimum Tolerans) | Geçti |
| `isFinal` Koruması & 45 sn Sessizlik Dönüşü | Kısmi paket engeli + `offTextSpeech` + dönüş doğrulandı | Geçti |
| 10 Sayfa PDFKit Çıkarma & Bellek | 1.440 kelime · **`64,7 ms`** · **`+1,2 MB`** | Geçti |
| 316 Sayfa / 99.471 Kelime Canlı Takip (132 sn, Apple Cihaz İçi) | Pik **`168,6 MB`** → Duraklatma **`125,4 MB`** (`delta: 0 MB`) · **`60 FPS`** · Isı: **Normal** | Geçti |

| Yerleşik Donanım Test Paketi (4/4) | Canlı Telemetri HUD (316 Sayfa · 60 FPS) |
| :---: | :---: |
| <img src="assets/screenshots/device-benchmark-iphone15.jpg" width="260" alt="iPhone 15 Donanım Test Paketi" /> | <img src="assets/screenshots/telemetry-hud-reader.jpg" width="260" alt="t'Lectio Canlı Telemetri HUD" /> |

### 400 Sayfa / 50+ MB Stres & Ardışık OCR Doğrulaması (2026-12-21)

| Senaryo | Belge Profili | Pik Bellek | Dengelenen Bellek | Kare Hızı / Isı | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **50+ MB Çift Sütun Stres** | 400 sayfa · 49.920 kelime · görsel + çift sütun | **`177.0 MB`** | **`109.9 MB`** (`+7.7 MB`) | `58–60 FPS` · `Normal` | **GEÇTİ** (Sol→sağ sütun sırası + Off-Text OK) |
| **Ardışık OCR & Sayfa Atlama** | 301 syf (55.465 kel.) → 199 syf (31.501 kel.) | **`227.7 MB`** | **`123.0 MB`** | `60 FPS` · `Normal` | **GEÇTİ** (Sızıntısız temiz geri dönüş) |
| **Yerleşik 4'lü Test Paketi (Sıcak)** | 500 sıralı + 22 bozuk + 45 sn + 10 syf PDFKit | `+2.4 MB` | — | `60 Hz` · `Normal` | **4/4 GEÇTİ** (Ort. **`0.006 ms`**, P95 **`0.007 ms`**) |
