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

## Métricas Verificadas en Dispositivo Físico — iPhone 15 (`iPhone15,4`)

Medido el 20 de diciembre de 2026 en **iPhone 15 (`iPhone15,4`, iOS 27.0, 5 GB RAM, 60 Hz)** con la suite de pruebas integrada y una novela real en PDF de 316 páginas (99.471 palabras / 19.194 frases):

| Prueba / Escenario | Resultado Medido | Estado |
| :--- | :--- | :--- |
| Emparejamiento Secuencial (500 palabras) | `500/500` · Prom **`0,011 ms`** · P95 **`0,015 ms`** | Aprobado |
| 22 Casos con Ruido / Acento / TR-EN | **`22/22`** acertados (Tolerancia Máxima) | Aprobado |
| Guardia `isFinal` y Recuperación tras 45 s | Bloqueo parcial + `offTextSpeech` + retorno verificados | Aprobado |
| Extracción PDFKit (10 páginas) y Memoria | 1.440 palabras · **`64,7 ms`** · **`+1,2 MB`** | Aprobado |
| Seguimiento en Vivo (316 págs., 132 s, Apple Local) | Pico **`168,6 MB`** → Pausa **`125,4 MB`** (`delta: 0 MB`) · **`60 FPS`** · Térmica: **Normal** | Aprobado |

| Suite de Pruebas en Dispositivo (4/4) | HUD de Telemetría en Vivo (316 págs. · 60 FPS) |
| :---: | :---: |
| <img src="assets/screenshots/device-benchmark-iphone15.jpg" width="260" alt="Pruebas en iPhone 15" /> | <img src="assets/screenshots/telemetry-hud-reader.jpg" width="260" alt="HUD Telemetría t'Lectio" /> |

### Estrés de 400 Páginas / 50+ MB y OCR Consecutivo (2026-12-21)

| Escenario | Perfil del Documento | Memoria Pico | Memoria Estabilizada | FPS / Térmico | Resultado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Estrés 50+ MB Doble Columna** | 400 págs · 49.920 palabras · mapas de bits + 2 columnas | **`177.0 MB`** | **`109.9 MB`** (`+7.7 MB`) | `58–60 FPS` · `Normal` | **APROBADO** (Orden izq.→der. + Off-Text OK) |
| **OCR Consecutivo y Salto** | 301 págs (55.465 pal.) → 199 págs (31.501 pal.) | **`227.7 MB`** | **`123.0 MB`** | `60 FPS` · `Normal` | **APROBADO** (Descarga limpia sin fugas) |
| **Suite Integrada 4/4 (Caliente)** | 500 sec. + 22 ruidosas + 45s + 10 págs PDFKit | `+2.4 MB` | — | `60 Hz` · `Normal` | **4/4 APROBADO** (Prom. **`0.006 ms`**, P95 **`0.007 ms`**) |
