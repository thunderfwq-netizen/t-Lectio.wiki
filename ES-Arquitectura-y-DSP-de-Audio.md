<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Mimari-ve-Ses-DSP-Analizi) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Architecture-and-Audio-DSP) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🧭 Arquitectura del Sistema y Análisis DSP de Audio

t'Lectio ejecuta un flujo modular de 5 etapas que convierte el audio del micrófono en resaltados de palabras sobre el PDF en cuestión de milisegundos.

```mermaid
flowchart TB
    MIC["🎙️ Entrada de Micrófono AVAudioEngine"] --> DSP["ClassroomAudioProcessor<br/>120Hz HPF → 250Hz De-Mud → 3.2kHz Boost → AGC + tanh"]
    DSP --> COORD["SpeechPipelineCoordinator<br/>Bloqueo Generacional y Respaldo Automático"]
    COORD --> APPLE["Apple SpeechAnalyzer / SFSpeechRecognizer<br/>En el Dispositivo (Sin Conexión)"]
    COORD --> CLOUD["Deepgram WS y CloudSTTStreamingService<br/>Flujo en Vivo PCM16 Mono 16 kHz"]
    APPLE --> NORM["TextNormalizer y SpeechArticulationEngine"]
    CLOUD --> NORM
    NORM --> MATCH["WordMatcherEngine<br/>Lookahead (6–14) · Bigram · Wide Resync · offTextSpeech"]
    MATCH --> UI1["📄 PDFKitContainerView (Capa CALayer)"]
    MATCH --> UI2["🔔 TurnAlerts (Búfer 10s · Vibración 4 Pulsos)"]
    MATCH --> UI3["🪟 PiPMiniCardManager y FocusReaderView"]
```

---

## 1. Cadena DSP de Audio para Aulas en 4 Etapas (`ClassroomAudioProcessor.swift`)

Antes de enviar el audio a cualquier motor STT, `ClassroomAudioProcessor` aplica una cadena acelerada por `Accelerate / vDSP`:

| Etapa | Filtro / Algoritmo | Parámetros | Función Acústica |
| :---: | :--- | :--- | :--- |
| **1** | **High-Pass Biquad** | `120 Hz`, `Q = 0.707` | Elimina zumbidos de climatización, pisadas y golpes de mesa |
| **2** | **De-Mud Peaking EQ** | `250 Hz`, `-4.5 dB`, `Q = 1.2` | Reduce la reverberación grave en aulas de hormigón y auditorios |
| **3** | **Presence Boost EQ** | `3.2 kHz`, `+6.5 dB`, `Q = 1.1` | Realza las consonantes clave para la inteligibilidad del habla |
| **4** | **AGC Adaptativo + Limitador** | `5.5x` (Equilibrado) / `8.5x` (Ultralejano) + `tanh` | Amplifica voces lejanas sin distorsión por recorte (*clipping*) |

---

## 2. Máquina de Estados de Emparejamiento (`WordMatcherEngine.swift`)

- **Ventana de Anticipación (*Lookahead*):** Configurable entre `6–14` palabras (ampliada a `14+` en Modo Aula), limitando palabras vacías (*stop words*) a 1 palabra para evitar saltos falsos.
- **Puntuación de Bigramas y Fonética:** Prioriza coincidencias consecutivas de 2 palabras (`matchedSpan: 2`) y recurre a `SpeechArticulationEngine` ante variaciones de pronunciación.
- **Resincronización Amplia (*Wide Resync*):** Si el ponente salta varias frases adelante, valida al menos 2 palabras consecutivas y se vuelve a fijar con confianza `0.85`.
- **Discurso Fuera del Texto (`offTextSpeech`):** Mantiene el cursor estable durante digresiones (`offTextDelaySeconds`) y retoma el seguimiento automáticamente al volver al PDF.

---

## 3. Vision OCR Adaptable a Temperatura y Batería (`VisionOCRService.swift`)

| Estado Térmico del Dispositivo | Dimensión Máx. | Escala (`baseScale`) | Nivel de Vision |
| :--- | :---: | :---: | :--- |
| **Nominal** | `2000 px` | `2.0x` | `.accurate` |
| **Moderado / Bajo Consumo** | `1500 px` | `1.60x` | `.accurate` |
| **Alto / Crítico** | `1280 px` | `1.35x` | `.fast` |
