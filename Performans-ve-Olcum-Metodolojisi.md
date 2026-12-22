# Performans ve Ölçüm Metodolojisi

> 🌍 [Türkçe](Performans-ve-Olcum-Metodolojisi) · [English](EN-Performance-and-Benchmarks) · [Español](ES-Rendimiento-y-Metricas)

t'Lectio, performans iddialarını tahmine değil uygulama içi gerçek zamanlı telemetriye ve fiziksel iPhone ölçümlerine dayandırır.

## Yerleşik Canlı Telemetri (`StealthDiagnosticsHUD` + `LiveDiagnosticsMonitor`)
Ayarlar ekranındaki sürüm satırına **5 kez dokunarak** açılan gizli teşhis şeridi, gerçek iPhone üzerinde şu metrikleri anlık ölçer ve JSON olarak kopyalar:
- **RAM (`phys_footprint`):** Anlık bellek, oturum pik değeri ve başlangıç farkı (`+MB`).
- **Kare Hızı ve Hitch:** `CADisplayLink` tabanlı FPS, takılma (`hitch`) sayısı ve maksimum kare süresi (`ms`). ProMotion (120 Hz) cihazlarda düşük güç veya yüksek ısıda otomatik 30–60 Hz adaptif hız kısma uygulanır.
- **Termal ve Güç Durumu:** `ProcessInfo.thermalState` (`Normal`, `Ilık`, `Sıcak`, `Kritik`) ve Düşük Güç Modu.
- **İki Katmanlı Gecikme Ölçümü:**
  - `Eşl (ms)`: `WordMatcherEngine.averageMatchLatencyMs` (saf metin eşleştirme algoritması süresi).
  - `UI (ms)`: `ReaderViewModel.averagePipelineLatencyMs` (transkript girişinden PDF/PiP vurgu güncellemesine kadar ana iş parçacığı boru hattı süresi).

## Fiziksel iPhone Ölçüm Sonuçları (iPhone 15 · iOS 27.0 — 22 Aralık 2026)
> Aşağıdaki değerler gerçek **iPhone 15 (`iPhone15,4`, 60 Hz)** üzerinde canlı telemetri HUD ve JSON dışa aktarımıyla doğrulanmıştır (ayrıntılar: `DEVICE_TEST_MATRIX.md`).

| Senaryo | Cihaz / iOS | Eşl (ms) | UI (ms) | RAM / Pik (MB) | FPS / Hitch | Termal Durum |
|---------|-------------|----------|---------|----------------|-------------|--------------|
| Yerleşik 4'lü Benchmark (500 kel. + 10 syf PDFKit) | iPhone 15 / iOS 27.0 | Ort. `0.011` (P95 `0.016`) | `0.00` | `119.8` / Pik `161.0` (`+1.2`) | `60 FPS` / `4` | Normal |
| 316 syf (99.471 kel.) Apple Cihaz İçi Canlı Okuma | iPhone 15 / iOS 27.0 | `< 0.7` | `1.16–6.72` | `125.4` / Pik `168.6` (`0` delta) | `60 FPS` | Normal |
| 25 dk Arka Plan + PiP (Deepgram + Aktif Oyun) | iPhone 15 / iOS 27.0 | `0.17–0.68` | `0.00` | `136.4 → 143.8` / Pik `236.0` (`+7.4`) | `60 FPS` / `22` | Normal |
| Uçak Modu → Apple Fallback → Deepgram Dönüşü | iPhone 15 / iOS 27.0 | `0.17–0.68` | `0.00` | `129.5 → 121.5` / Pik `130.7` (`0` delta) | `60 FPS` / `6` | Normal |
| 400 syf / 50+ MB Çift Sütun Stres & 301+199 syf OCR | iPhone 15 / iOS 27.0 | `< 1.0` | `< 7.0` | Pik `177.0 → 109.9` / OCR `227.7 → 123.0` | `58–60 FPS` | Normal |
