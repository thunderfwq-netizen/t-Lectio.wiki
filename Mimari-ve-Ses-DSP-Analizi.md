<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Architecture-and-Audio-DSP) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Arquitectura-y-DSP-de-Audio)

</div>

---
# 🧭 Sistem Mimarisi ve Ses DSP Analizi

> [!NOTE]
> Bu sayfa, t'Lectio'nun mikrofon girişinden PDF ekranındaki `CALayer` vurgusuna kadar çalışan gerçek zamanlı ses ve eşleştirme boru hattını açıklar.

## 1. 4 Aşamalı Sınıf Sesi DSP Zinciri (`ClassroomAudioProcessor.swift`)

```mermaid
flowchart LR
    IN["🎙️ Ham Mikrofon PCM"] --> F1["1. High-Pass Biquad<br/>120 Hz · Q=0.707"]
    F1 --> F2["2. De-Mud Peaking EQ<br/>250 Hz · -4.5 dB"]
    F2 --> F3["3. Presence Boost EQ<br/>3.2 kHz · +6.5 dB"]
    F3 --> F4["4. Adaptif AGC + tanh<br/>5.5x / 8.5x · vDSP"]
    F4 --> OUT["🔊 Temiz 16 kHz Ses Akışı"]
```

| Aşama | Filtre | Parametre | Çözdüğü Akustik Sorun |
| :---: | :--- | :--- | :--- |
| **1** | **High-Pass Biquad** | `120 Hz`, `Q = 0.707` | Klima, ayak sesi ve masa titreşimi uğultusu |
| **2** | **De-Mud Peaking EQ** | `250 Hz`, `-4.5 dB`, `Q = 1.2` | Beton sınıf ve amfilerdeki boğuk alt-orta yankı |
| **3** | **Presence Boost EQ** | `3.2 kHz`, `+6.5 dB`, `Q = 1.1` | Konuşma anlaşılırlığını belirleyen ünsüz netliği |
| **4** | **Adaptif AGC + Soft Limiter** | `5.5x` / `8.5x` (`vDSP_vsmul`) + `tanh` | Arka sıradaki kısık sesleri kırpma yapmadan yükseltme |

---

## 2. `WordMatcherEngine` Durum Makinesi

```mermaid
stateDiagram-v2
    [*] --> Tracking: PDF Yüklendi & Dinleme Başladı
    Tracking --> Tracking: Bigram / Fonetik Eşleşme (Lookahead 6–14)
    Tracking --> WideResync: Konuşmacı İleri Atladı (2+ ardışık kelime)
    WideResync --> Tracking: 0.85 Güvenle Yeni Satıra Kilitlendi
    Tracking --> OffTextSpeech: offTextDelaySeconds boyunca eşleşme yok
    OffTextSpeech --> Tracking: PDF Metnine Dönüş Algılandı
```

<details>
<summary><b>🔬 Eşleştirme Motoru Teknik Parametreleri (WordMatcherEngine.swift)</b></summary>
<br/>

- **İleri Bakış Penceresi:** `6–14` kelime (Sınıf Modunda en az `14`).
- **Stop-Word Koruması:** Sık geçen bağlaçlarda tarama `1` kelimeyle sınırlandırılarak hatalı sıçramalar önlenir.
- **Üstel Güven Ortalaması:** `rollingMatchConfidence = 0.30 * yeni + 0.70 * önceki`.
- **Sıfır-Annotation Vurgu:** `PDFKitContainerView.swift`, `PDFAnnotation` yerine özel `CALayer` kullanır; elle kaydırma yapıldığında 3 saniyelik manuel kaydırma koruması devreye girer.

</details>

---

## 3. Kesintisiz Bulut → Apple Speech Yedek Geçişi (`SpeechPipelineCoordinator.swift`)

```mermaid
sequenceDiagram
    participant Mic as AVAudioEngine
    participant Coord as SpeechPipelineCoordinator
    participant Cloud as Bulut STT (Deepgram / 6 Motor)
    participant Apple as Apple Speech (Yedek)

    Mic->>Coord: Canlı PCM16 Tamponları
    Coord->>Cloud: WebSocket / HTTP Ses Akışı
    Cloud-->>Coord: Kısmi & Kesin Transkript
    Note over Cloud,Coord: Ağ kesintisi veya API hatası
    Cloud--xCoord: onConnectionLost(reason)
    Coord->>Apple: Otomatik Yetki & Yedek Başlatma
    Mic->>Apple: Kesintisiz Ses Devri
    Apple-->>Coord: Transkript Akışı Devam Eder
```

---

## 4. Termal ve Pil Duyarlı Vision OCR (`VisionOCRService.swift`)

| `ProcessInfo.ThermalState` | Maks. Çözünürlük | Ölçek (`baseScale`) | Vision Seviyesi |
| :--- | :---: | :---: | :--- |
| **Nominal** | `2000 px` | `2.0x` | `.accurate` |
| **Fair / Düşük Güç** | `1500 px` | `1.60x` | `.accurate` |
| **Serious / Critical** | `1280 px` | `1.35x` | `.fast` |

## Çekirdek Alt Sistemler (PiP, OCR ve Öğrenme Zekâsı)
- **Picture-in-Picture & Arka Plan Ses (`PDFTakip/Audio/PiPMiniCardManager.swift`):** `AVSampleBufferDisplayLayer` + `CVPixelBufferPool` ile tek hedefli (App Extension gerektirmeyen) canlı küçük takip kartı üretir; ekran kilitli veya başka uygulama açıkken aktif kelimeyi, ilerleme çubuğunu ve sıra uyarısını gösterir.
- **PDF İşleme ve Vision OCR (`PDFTakip/Core/PDF/PDFExtractor.swift`, `VisionOCRService.swift`):** 5 baytlık sihirli PDF başlık doğrulaması, çift sütunlu akademik sayfa sıralaması, taranmış sayfalar için cihaz içi `VNRecognizeTextRequest` OCR ve yerel önbellekleme sunar.
- **Kelime Defteri, AI Anlam ve Öğrenme Zekâsı (`VocabularyStore`, `AIWordMeaningService`, `LearningIntelligenceStore`):** Zorlanılan veya atlanan kelimeleri, sayfa duraksamalarını ve isteğe bağlı Gemini bağlamsal anlamlandırmasını yerel olarak takip eder.
