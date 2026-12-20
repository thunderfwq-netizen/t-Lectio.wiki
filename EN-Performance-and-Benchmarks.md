# Performance & Benchmarking Methodology

> 🌍 [Türkçe](Performans-ve-Olcum-Metodolojisi) · [English](EN-Performance-and-Benchmarks) · [Español](ES-Rendimiento-y-Metricas)

t'Lectio separates built-in runtime telemetry from physical hardware benchmarks rather than publishing synthetic estimates.

## Built-in Live Telemetry (`StealthDiagnosticsHUD` + `LiveDiagnosticsMonitor`)
Tapping the version row in Settings **5 times** reveals a compact diagnostics overlay capable of copying a live JSON telemetry snapshot:
- **Physical RAM (`phys_footprint`):** Current memory, session peak, and delta (`+MB`).
- **Frame Rate & Hitches:** `CADisplayLink` FPS, hitch counter, and max frame duration (`ms`), with adaptive 30–60 Hz throttling on ProMotion devices under Low Power or elevated thermal states.
- **Thermal & Power State:** `ProcessInfo.thermalState` and Low Power Mode tracking.
- **Two-Layer Latency Breakdown:**
  - `Eşl (ms)`: `WordMatcherEngine.averageMatchLatencyMs` (pure token-matching algorithm time).
  - `UI (ms)`: `ReaderViewModel.averagePipelineLatencyMs` (MainActor pipeline from transcript arrival to PDF/PiP highlight commit).

## Physical iPhone Benchmark Table (Hardware Verification)
> Populated from real 30–60 minute physical iPhone sessions (no fabricated numbers).

| Scenario | Device / iOS | Match (ms) | UI (ms) | Peak RAM (MB) | Avg FPS / Hitches | 30-min Battery Drain | Thermal State |
|----------|--------------|------------|---------|---------------|-------------------|----------------------|---------------|
| 10-page PDF + Apple On-Device | *(Pending device run)* | — | — | — | — | — | — |
| 120-page PDF + Deepgram Nova-3 | *(Pending device run)* | — | — | — | — | — | — |
| Amphitheater Mode + Background PiP | *(Pending device run)* | — | — | — | — | — | — |

## Verified Physical Device Benchmarks — iPhone 15 (`iPhone15,4`)

Measured on **iPhone 15 (`iPhone15,4`, iOS 27.0, 5 GB RAM, 60 Hz)** on December 20, 2026 using the built-in On-Device Benchmark Suite and a real 316-page (99,471-word / 19,194-sentence) Turkish novel PDF:

| Benchmark / Scenario | Measured Result | Status |
| :--- | :--- | :--- |
| 500-Word Sequential Matching | `500/500` · Avg **`0.011 ms`** · P95 **`0.015 ms`** | Pass |
| 22 Noisy / Accented / TR-EN Suite | **`22/22`** matched (Max Tolerance) | Pass |
| `isFinal` Guard & 45s Silence Recovery | Partial guard + `offTextSpeech` + resume verified | Pass |
| 10-Page PDFKit Extraction & Memory | 1,440 words · **`64.7 ms`** · **`+1.2 MB`** | Pass |
| 316-Page / 99,471-Word Live Tracking (132s, Apple On-Device) | Peak **`168.6 MB`** → Paused **`125.4 MB`** (`delta: 0 MB`) · **`60 FPS`** · Thermal: **Normal** | Pass |

| Built-in Hardware Benchmark Suite (4/4) | Live Telemetry HUD (316 Pages · 60 FPS) |
| :---: | :---: |
| <img src="assets/screenshots/device-benchmark-iphone15.jpg" width="260" alt="iPhone 15 Hardware Benchmarks" /> | <img src="assets/screenshots/telemetry-hud-reader.jpg" width="260" alt="t'Lectio Live Telemetry HUD" /> |
