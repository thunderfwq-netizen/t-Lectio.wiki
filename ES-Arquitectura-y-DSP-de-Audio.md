<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Mimari-ve-Ses-DSP-Analizi) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Architecture-and-Audio-DSP) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🧭 Arquitectura del Sistema y Análisis DSP de Audio

> [!NOTE]
> Esta página detalla el procesamiento de audio en tiempo real, la máquina de estados de emparejamiento y el respaldo automático ante desconexiones.

## 1. Cadena DSP de Audio para Aulas (`ClassroomAudioProcessor.swift`)

```mermaid
flowchart LR
    IN["🎙️ PCM de Micrófono"] --> F1["1. High-Pass Biquad<br/>120 Hz · Q=0.707"]
    F1 --> F2["2. De-Mud Peaking EQ<br/>250 Hz · -4.5 dB"]
    F2 --> F3["3. Presence Boost EQ<br/>3.2 kHz · +6.5 dB"]
    F3 --> F4["4. AGC Adaptativo + tanh<br/>5.5x / 8.5x · vDSP"]
    F4 --> OUT["🔊 Audio Limpio 16 kHz"]
```

## 2. Máquina de Estados `WordMatcherEngine`

```mermaid
stateDiagram-v2
    [*] --> Tracking: PDF Cargado y Escuchando
    Tracking --> Tracking: Coincidencia Bigrama / Fonética (Lookahead 6–14)
    Tracking --> WideResync: El Ponente Saltó Adelante (2+ palabras)
    WideResync --> Tracking: Bloqueado con Confianza 0.85
    Tracking --> OffTextSpeech: Sin coincidencia tras offTextDelaySeconds
    OffTextSpeech --> Tracking: Retorno al Texto del PDF
```

## 3. Respaldo Automático Nube → Apple Speech

```mermaid
sequenceDiagram
    participant Mic as AVAudioEngine
    participant Coord as SpeechPipelineCoordinator
    participant Cloud as STT en la Nube (Deepgram / 6 Motores)
    participant Apple as Apple Speech (Respaldo)

    Mic->>Coord: Búferes PCM16 en Vivo
    Coord->>Cloud: Flujo WebSocket / HTTP
    Cloud-->>Coord: Transcripciones Parciales y Finales
    Note over Cloud,Coord: Corte de red o error de API
    Cloud--xCoord: onConnectionLost(reason)
    Coord->>Apple: Inicio Automático de Respaldo
    Mic->>Apple: Traspaso de Audio sin Cortes
    Apple-->>Coord: Continuidad del Seguimiento
```

## 4. Vision OCR Adaptable a Temperatura (`VisionOCRService.swift`)

| `ProcessInfo.ThermalState` | Dimensión Máx. | Escala (`baseScale`) | Nivel Vision |
| :--- | :---: | :---: | :--- |
| **Nominal** | `2000 px` | `2.0x` | `.accurate` |
| **Moderado / Bajo Consumo** | `1500 px` | `1.60x` | `.accurate` |
| **Alto / Crítico** | `1280 px` | `1.35x` | `.fast` |

## Subsistemas Principales (PiP, OCR e Inteligencia de Aprendizaje)
- **Picture-in-Picture y Audio en Segundo Plano (`PDFTakip/Audio/PiPMiniCardManager.swift`):** Renderiza una minitarjeta teleprompter en vivo con `AVSampleBufferDisplayLayer` + `CVPixelBufferPool` en un solo objetivo (sin App Extension de pago), mostrando palabra activa, progreso y alerta de turno.
- **Extracción PDF y Vision OCR (`PDFTakip/Core/PDF/PDFExtractor.swift`, `VisionOCRService.swift`):** Valida cabeceras PDF de 5 bytes, reconstruye orden de lectura en doble columna, ejecuta OCR local `VNRecognizeTextRequest` para páginas escaneadas y guarda caché local.
- **Vocabulario, Significados IA e Inteligencia de Aprendizaje (`VocabularyStore`, `AIWordMeaningService`, `LearningIntelligenceStore`):** Registra palabras omitidas o de baja confianza, pausas por página y definiciones contextuales opcionales con Gemini.
