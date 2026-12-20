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
