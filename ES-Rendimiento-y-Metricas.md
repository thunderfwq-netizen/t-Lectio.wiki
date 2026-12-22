# Rendimiento y Metodología de Medición

> 🌍 [Türkçe](Performans-ve-Olcum-Metodolojisi) · [English](EN-Performance-and-Benchmarks) · [Español](ES-Rendimiento-y-Metricas)

t'Lectio respalda sus métricas con telemetría integrada en tiempo real y mediciones verificadas en iPhone físico, sin cifras estimadas.

## Telemetría Integrada (`StealthDiagnosticsHUD` + `LiveDiagnosticsMonitor`)
Al tocar **5 veces** la fila de versión en Ajustes se activa la barra de diagnóstico con exportación JSON:
- **RAM Física (`phys_footprint`):** Memoria actual, pico de sesión y variación (`+MB`).
- **FPS y Hitches:** Medición `CADisplayLink` con reducción adaptativa de frecuencia (30–60 Hz) en pantallas ProMotion bajo modo de bajo consumo o calor elevado.
- **Estado Térmico y Energía:** `ProcessInfo.thermalState` y Modo de Bajo Consumo.
- **Latencia en Dos Capas:**
  - `Eşl (ms)`: Tiempo puro del motor `WordMatcherEngine`.
  - `UI (ms)`: Tiempo completo en MainActor desde la llegada del transkript hasta el resaltado en PDF/PiP.

## Resultados en iPhone Físico (iPhone 15 · iOS 27.0 — 22 dic. 2026)
> Medidos en hardware real **iPhone 15 (`iPhone15,4`, 60 Hz)** mediante HUD en vivo y exportación JSON (matriz completa en `DEVICE_TEST_MATRIX.md`).

| Escenario | Dispositivo / iOS | Match (ms) | UI (ms) | RAM / Pico (MB) | FPS / Hitches | Térmico |
|-----------|-------------------|------------|---------|-----------------|---------------|---------|
| Benchmark Integrado (500 pal. + 10 pág. PDFKit) | iPhone 15 / iOS 27.0 | Prom. `0.011` (P95 `0.016`) | `0.00` | `119.8` / Pico `161.0` (`+1.2`) | `60 FPS` / `4` | Normal |
| Lectura Local Apple (316 pág. / 99.471 pal.) | iPhone 15 / iOS 27.0 | `< 0.7` | `1.16–6.72` | `125.4` / Pico `168.6` (`0` delta) | `60 FPS` | Normal |
| 25 Min Segundo Plano + PiP (Deepgram + Juego) | iPhone 15 / iOS 27.0 | `0.17–0.68` | `0.00` | `136.4 → 143.8` / Pico `236.0` (`+7.4`) | `60 FPS` / `22` | Normal |
| Modo Avión → Apple Local → Retorno Deepgram | iPhone 15 / iOS 27.0 | `0.17–0.68` | `0.00` | `129.5 → 121.5` / Pico `130.7` (`0` delta) | `60 FPS` / `6` | Normal |
| Estrés 400 pág. / 50+ MB y OCR 301+199 pág. | iPhone 15 / iOS 27.0 | `< 1.0` | `< 7.0` | Pico `177.0 → 109.9` / OCR `227.7 → 123.0` | `58–60 FPS` | Normal |
