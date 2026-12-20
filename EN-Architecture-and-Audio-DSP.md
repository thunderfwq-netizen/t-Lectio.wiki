<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Mimari-ve-Ses-DSP-Analizi) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Arquitectura-y-DSP-de-Audio)

</div>

---
# 🧭 System Architecture & Audio DSP Deep Dive

> [!NOTE]
> This page details t'Lectio's real-time audio conditioning, speech alignment state machine, and fail-safe cloud-to-on-device fallback pipeline.

## 1. 4-Stage Classroom Audio DSP (`ClassroomAudioProcessor.swift`)

```mermaid
flowchart LR
    IN["🎙️ Raw Mic PCM"] --> F1["1. High-Pass Biquad<br/>120 Hz · Q=0.707"]
    F1 --> F2["2. De-Mud Peaking EQ<br/>250 Hz · -4.5 dB"]
    F2 --> F3["3. Presence Boost EQ<br/>3.2 kHz · +6.5 dB"]
    F3 --> F4["4. Adaptive AGC + tanh<br/>5.5x / 8.5x · vDSP"]
    F4 --> OUT["🔊 Clean 16 kHz Audio"]
```

| Stage | Filter | Parameters | Acoustic Problem Solved |
| :---: | :--- | :--- | :--- |
| **1** | **High-Pass Biquad** | `120 Hz`, `Q = 0.707` | HVAC hum, footsteps, and desk rumble |
| **2** | **De-Mud Peaking EQ** | `250 Hz`, `-4.5 dB`, `Q = 1.2` | Low-mid boominess in concrete lecture halls |
| **3** | **Presence Boost EQ** | `3.2 kHz`, `+6.5 dB`, `Q = 1.1` | Consonant clarity critical for speech recognition |
| **4** | **Adaptive AGC + Soft Limiter** | `5.5x` / `8.5x` (`vDSP_vsmul`) + `tanh` | Lifts distant speakers without hard clipping |

---

## 2. `WordMatcherEngine` State Machine

```mermaid
stateDiagram-v2
    [*] --> Tracking: PDF Loaded & Listening
    Tracking --> Tracking: Bigram / Phonetic Match (Lookahead 6–14)
    Tracking --> WideResync: Speaker Jumped Ahead (2+ consecutive words)
    WideResync --> Tracking: Re-locked at 0.85 Confidence
    Tracking --> OffTextSpeech: No match for offTextDelaySeconds
    OffTextSpeech --> Tracking: Return to PDF Text Detected
```

---

## 3. Fail-Safe Cloud → Apple Speech Auto-Fallback

```mermaid
sequenceDiagram
    participant Mic as AVAudioEngine
    participant Coord as SpeechPipelineCoordinator
    participant Cloud as Cloud STT (Deepgram / 6 Engines)
    participant Apple as Apple Speech (Fallback)

    Mic->>Coord: Live PCM16 Buffers
    Coord->>Cloud: WebSocket / HTTP Stream
    Cloud-->>Coord: Partial & Final Transcripts
    Note over Cloud,Coord: Network drop or API error
    Cloud--xCoord: onConnectionLost(reason)
    Coord->>Apple: Auto-Authorize & Start Fallback
    Mic->>Apple: Seamless Audio Handoff
    Apple-->>Coord: Continuous Transcript Stream
```

---

## 4. Thermal- & Battery-Adaptive Vision OCR (`VisionOCRService.swift`)

| `ProcessInfo.ThermalState` | Max Dimension | Scale (`baseScale`) | Vision Level |
| :--- | :---: | :---: | :--- |
| **Nominal** | `2000 px` | `2.0x` | `.accurate` |
| **Fair / Low Power** | `1500 px` | `1.60x` | `.accurate` |
| **Serious / Critical** | `1280 px` | `1.35x` | `.fast` |

## Core Subsystems (PiP, OCR & Learning Intelligence)
- **Picture-in-Picture & Background Audio (`PDFTakip/Audio/PiPMiniCardManager.swift`):** Renders a live teleprompter mini-card via `AVSampleBufferDisplayLayer` + `CVPixelBufferPool` inside a single target (no paid App Extension), keeping the active word, progress bar, and turn alert visible while multitasking.
- **PDF Extraction & Vision OCR (`PDFTakip/Core/PDF/PDFExtractor.swift`, `VisionOCRService.swift`):** Performs 5-byte PDF magic-header validation, two-column academic reading-order reconstruction, on-device `VNRecognizeTextRequest` OCR for scanned pages, and local token caching.
- **Vocabulary, AI Meanings & Learning Intelligence (`VocabularyStore`, `AIWordMeaningService`, `LearningIntelligenceStore`):** Tracks skipped/low-confidence words, page pause hotspots, and optional Gemini contextual definitions locally.
