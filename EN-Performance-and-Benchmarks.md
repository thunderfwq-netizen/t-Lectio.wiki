# Performance & Benchmarking Methodology

> 🌍 [Türkçe](Performans-ve-Olcum-Metodolojisi) · [English](EN-Performance-and-Benchmarks) · [Español](ES-Rendimiento-y-Metricas)

t'Lectio grounds performance metrics in built-in runtime telemetry and physical iPhone measurements rather than synthetic estimates.

## Built-in Live Telemetry (`StealthDiagnosticsHUD` + `LiveDiagnosticsMonitor`)
Tapping the version row in Settings **5 times** reveals a compact diagnostics overlay capable of copying a live JSON telemetry snapshot:
- **Physical RAM (`phys_footprint`):** Current memory, session peak, and delta (`+MB`).
- **Frame Rate & Hitches:** `CADisplayLink` FPS, hitch counter, and max frame duration (`ms`), with adaptive 30–60 Hz throttling on ProMotion devices under Low Power or elevated thermal states.
- **Thermal & Power State:** `ProcessInfo.thermalState` and Low Power Mode tracking.
- **Two-Layer Latency Breakdown:**
  - `Eşl (ms)`: `WordMatcherEngine.averageMatchLatencyMs` (pure token-matching algorithm time).
  - `UI (ms)`: `ReaderViewModel.averagePipelineLatencyMs` (MainActor pipeline from transcript arrival to PDF/PiP highlight commit).

## Physical iPhone Benchmark Results (iPhone 15 · iOS 27.0 — Dec 22, 2026)
> Measured on real **iPhone 15 (`iPhone15,4`, 60 Hz)** hardware via live HUD telemetry and JSON export (full matrix in `DEVICE_TEST_MATRIX.md`).

| Scenario | Device / iOS | Match (ms) | UI (ms) | RAM / Peak (MB) | FPS / Hitches | Thermal State |
|----------|--------------|------------|---------|-----------------|---------------|---------------|
| Built-in 4-Suite Benchmark (500w + 10p PDFKit) | iPhone 15 / iOS 27.0 | Avg `0.011` (P95 `0.016`) | `0.00` | `119.8` / Peak `161.0` (`+1.2`) | `60 FPS` / `4` | Normal |
| 316-page (99,471w) Apple On-Device Live Reading | iPhone 15 / iOS 27.0 | `< 0.7` | `1.16–6.72` | `125.4` / Peak `168.6` (`0` delta) | `60 FPS` | Normal |
| 25-Min Background + PiP (Deepgram + Active Game) | iPhone 15 / iOS 27.0 | `0.17–0.68` | `0.00` | `136.4 → 143.8` / Peak `236.0` (`+7.4`) | `60 FPS` / `22` | Normal |
| Airplane Mode → Apple Fallback → Deepgram Return | iPhone 15 / iOS 27.0 | `0.17–0.68` | `0.00` | `129.5 → 121.5` / Peak `130.7` (`0` delta) | `60 FPS` / `6` | Normal |
| 400p / 50+ MB Dual-Column Stress & 301+199p OCR | iPhone 15 / iOS 27.0 | `< 1.0` | `< 7.0` | Peak `177.0 → 109.9` / OCR `227.7 → 123.0` | `58–60 FPS` | Normal |
