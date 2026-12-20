# Rendimiento y Metodología de Medición

> 🌍 [Türkçe](Performans-ve-Olcum-Metodolojisi) · [English](EN-Performance-and-Benchmarks) · [Español](ES-Rendimiento-y-Metricas)

t'Lectio distingue claramente la telemetría integrada en tiempo real de las pruebas en hardware físico, sin publicar cifras estimadas.

## Telemetría Integrada (`StealthDiagnosticsHUD` + `LiveDiagnosticsMonitor`)
Al tocar **5 veces** la fila de versión en Ajustes se activa la barra de diagnóstico con exportación JSON:
- **RAM Física (`phys_footprint`):** Memoria actual, pico de sesión y variación (`+MB`).
- **FPS y Hitches:** Medición `CADisplayLink` con reducción adaptativa de frecuencia (30–60 Hz) en pantallas ProMotion bajo modo de bajo consumo o calor elevado.
- **Estado Térmico y Energía:** `ProcessInfo.thermalState` y Modo de Bajo Consumo.
- **Latencia en Dos Capas:**
  - `Eşl (ms)`: Tiempo puro del motor `WordMatcherEngine`.
  - `UI (ms)`: Tiempo completo en MainActor desde la llegada del transkript hasta el resaltado en PDF/PiP.

## Tabla de Pruebas en iPhone Físico
> Diseñada para completarse con sesiones reales de 30–60 min en iPhone físico (sin datos inventados).

| Escenario | Dispositivo / iOS | Match (ms) | UI (ms) | Pico RAM (MB) | FPS / Hitches | Batería (30 min) | Térmico |
|-----------|-------------------|------------|---------|---------------|---------------|------------------|---------|
| PDF 10 pág. + Apple Local | *(Pendiente)* | — | — | — | — | — | — |
| PDF 120 pág. + Deepgram Nova-3 | *(Pendiente)* | — | — | — | — | — | — |
| Modo Gran Auditorio + PiP | *(Pendiente)* | — | — | — | — | — | — |
