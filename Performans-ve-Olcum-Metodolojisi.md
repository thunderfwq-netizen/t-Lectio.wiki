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
