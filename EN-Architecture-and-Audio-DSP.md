<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Mimari-ve-Ses-DSP-Analizi) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Arquitectura-y-DSP-de-Audio)

</div>

---
# 🧭 System Architecture & Audio DSP Deep Dive

t'Lectio runs a modular 5-stage pipeline that transforms raw microphone audio into millisecond-accurate PDF word highlights.

```mermaid
flowchart TB
    MIC["🎙️ AVAudioEngine Microphone Input"] --> DSP["ClassroomAudioProcessor<br/>120Hz HPF → 250Hz De-Mud → 3.2kHz Boost → AGC + tanh"]
    DSP --> COORD["SpeechPipelineCoordinator<br/>Generation Lock & Auto-Fallback"]
    COORD --> APPLE["Apple SpeechAnalyzer / SFSpeechRecognizer<br/>On-Device (Offline)"]
    COORD --> CLOUD["Deepgram WS & CloudSTTStreamingService<br/>16 kHz Mono PCM16 Live Stream"]
    APPLE --> NORM["TextNormalizer & SpeechArticulationEngine"]
    CLOUD --> NORM
    NORM --> MATCH["WordMatcherEngine<br/>Lookahead (6–14) · Bigram · Wide Resync · offTextSpeech"]
    MATCH --> UI1["📄 PDFKitContainerView (CALayer Overlay)"]
    MATCH --> UI2["🔔 TurnAlerts (10s Buffer · 4-Pulse Haptics)"]
    MATCH --> UI3["🪟 PiPMiniCardManager & FocusReaderView"]
```

---

## 1. 4-Stage Classroom Audio DSP (`ClassroomAudioProcessor.swift`)

Before audio reaches any speech recognizer, `ClassroomAudioProcessor` runs a `vDSP`-accelerated 4-stage conditioning chain:

| Stage | Filter / Algorithm | Parameters | Acoustic Purpose |
| :---: | :--- | :--- | :--- |
| **1** | **High-Pass Biquad** | `120 Hz`, `Q = 0.707` | Eliminates HVAC hum, footsteps, and desk rumble |
| **2** | **De-Mud Peaking EQ** | `250 Hz`, `-4.5 dB`, `Q = 1.2` | Cuts low-mid reverberant boominess in concrete halls |
| **3** | **Presence Boost EQ** | `3.2 kHz`, `+6.5 dB`, `Q = 1.1` | Enhances consonant clarity critical for speech recognition |
| **4** | **Adaptive AGC + Soft Limiter** | `5.5x` (Balanced) / `8.5x` (Ultra-Distant) + `tanh` | Lifts distant speakers smoothly without hard clipping |

---

## 2. Word Alignment State Machine (`WordMatcherEngine.swift`)

- **Lookahead Window:** Configurable `6–14` words (automatically widened to `14+` in Classroom Mode). Stop words are capped at 1-word scan to prevent false jumps.
- **Bigram & Phonetic Scoring:** Prioritizes consecutive 2-word spans (`matchedSpan: 2`) and falls back to `SpeechArticulationEngine` for pronunciation variance.
- **Wide Resync:** When a speaker skips ahead several sentences, verifies at least 2 consecutive spoken tokens and re-locks at `0.85` confidence.
- **Off-Text Speech (`offTextSpeech`):** Holds the cursor steady during speaker digressions for `offTextDelaySeconds` and resumes automatically once the text is rejoined.
- **Rolling Confidence:** Exponentially smoothed (`0.30 * new + 0.70 * previous`) and fed into `t'Lectio Intelligence`.

---

## 3. Thermal- & Battery-Adaptive Vision OCR (`VisionOCRService.swift`)

| Device Thermal State | Max Dimension | Scale (`baseScale`) | Vision Level |
| :--- | :---: | :---: | :--- |
| **Nominal** | `2000 px` | `2.0x` | `.accurate` |
| **Fair / Low Power Mode** | `1500 px` | `1.60x` | `.accurate` |
| **Serious / Critical** | `1280 px` | `1.35x` | `.fast` |

OCR tokens are cached per document ID so reopened scanned PDFs load instantaneously.

---

## 4. Zero-Annotation PDF Overlay (`PDFKitContainerView.swift`)

Instead of mutating `PDFAnnotation` objects on every word (which triggers full page redraws and frame hitches), t'Lectio renders highlights on a dedicated `CALayer` overlay with a 3-second manual scroll guard.
