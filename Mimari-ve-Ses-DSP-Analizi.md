<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Architecture-and-Audio-DSP) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Arquitectura-y-DSP-de-Audio)

</div>

---
# 🧭 Sistem Mimarisi ve Ses DSP Analizi

t'Lectio, sesin mikrofondan alınıp PDF sayfasında milisaniyeler içinde kelime vurgusuna dönüşmesine kadar 5 bağımsız katmandan geçen modüler bir boru hattı kullanır.

```mermaid
flowchart TB
    MIC["🎙️ AVAudioEngine Mikrofon Girişi"] --> DSP["ClassroomAudioProcessor<br/>120Hz HPF → 250Hz De-Mud → 3.2kHz Boost → AGC + tanh"]
    DSP --> COORD["SpeechPipelineCoordinator<br/>Nesil (Generation) Kilidi & Otomatik Yedekleme"]
    COORD --> APPLE["Apple SpeechAnalyzer / SFSpeechRecognizer<br/>Cihaz İçi (Çevrimdışı)"]
    COORD --> CLOUD["Deepgram WS & CloudSTTStreamingService<br/>16 kHz Mono PCM16 Canlı Akış"]
    APPLE --> NORM["TextNormalizer & SpeechArticulationEngine"]
    CLOUD --> NORM
    NORM --> MATCH["WordMatcherEngine<br/>Lookahead (6–14) · Bigram · Wide Resync · offTextSpeech"]
    MATCH --> UI1["📄 PDFKitContainerView (CALayer Overlay)"]
    MATCH --> UI2["🔔 TurnAlerts (10sn Tampon · 4 Darbe Titreşim)"]
    MATCH --> UI3["🪟 PiPMiniCardManager & FocusReaderView"]
```

---

## 1. 4 Aşamalı Sınıf Sesi DSP Zinciri (`ClassroomAudioProcessor.swift`)

Standart mikrofon girişi büyük sınıflarda klima uğultusu, sıra gürültüsü ve tavan yankısı yüzünden konuşma tanıma doğruluğunu düşürür. t'Lectio, ses tamponlarını STT motoruna göndermeden önce `Accelerate / vDSP` hızlandırmalı 4 aşamalı zincirden geçirir:

| Aşama | Filtre / Algoritma | Parametre | Akustik Görev |
| :---: | :--- | :--- | :--- |
| **1** | **High-Pass Biquad** | `120 Hz`, `Q = 0.707` | Klima, ayak sesi, masa vurması ve düşük frekanslı uğultuyu keser |
| **2** | **De-Mud Peaking EQ** | `250 Hz`, `-4.5 dB`, `Q = 1.2` | Amfi ve beton sınıf duvarlarından dönen boğuk alt-orta yankıyı temizler |
| **3** | **Presence Boost EQ** | `3.2 kHz`, `+6.5 dB`, `Q = 1.1` | Konuşma anlaşılırlığını belirleyen ünsüz harfleri (s, ş, t, k, ç, f) netleştirir |
| **4** | **Adaptif AGC + Soft Limiter** | `5.5x` (Dengeli) / `8.5x` (Ultra Uzak) + `tanh` | Arka sıralardaki düşük sesleri kırpma (clipping) yapmadan normalize eder |

---

## 2. Kelime Eşleştirme Durum Makinesi (`WordMatcherEngine.swift`)

`WordMatcherEngine`, canlı gelen kısmi (partial) ve kesin (final) transkriptleri PDF'in önceden çıkarılmış `WordToken` dizisiyle hizalar:

- **İleri Bakış Penceresi (Lookahead):** Varsayılan `6–14` kelime aralığındadır; Sınıf Modunda en az `14` kelimeye genişletilir. Sık geçen bağlaç/edatlarda (*stop words*) yanlış sıçramayı önlemek için tarama `1` kelimeyle sınırlandırılır.
- **Bigram ve Fonetik Skorlama:** Tekil kelime yerine ardışık ikili kelime (`matchedSpan: 2`) eşleşmelerine öncelik verir; harf karışıklığı ve telaffuz farklarında `SpeechArticulationEngine` devreye girer.
- **Geniş Yeniden Yakalama (Wide Resync):** Konuşmacı birkaç cümle ileri atladığında ardışık en az 2 kelimeyi doğrulayarak `0.85` güven eşiğiyle otomatik yeni satıra kilitlenir.
- **PDF Dışı Konuşma (`offTextSpeech`):** Konuşmacı metinden ayrılıp kendi yorumunu yaptığında motor takibi bozmaz, `offTextDelaySeconds` süresi kadar bekler ve metne dönüldüğünde kaldığı yerden devam eder.
- **Kayan Güven Ortalaması:** Her eşleşmede üstel ağırlıklı güven puanı (`0.30 * yeni + 0.70 * önceki`) güncellenir ve `t'Lectio Intelligence` raporuna aktarılır.

---

## 3. Termal ve Pil Duyarlı Vision OCR (`VisionOCRService.swift`)

Taranmış (görüntü tabanlı) PDF'ler işlenirken iPhone'un aşırı ısınmasını ve pil tüketimini önlemek için `ProcessInfo.processInfo.thermalState` dinamik olarak izlenir:

| Cihaz Termal Durumu | Maks. Kenar Boyutu | Ölçek (`baseScale`) | Vision Seviyesi |
| :--- | :---: | :---: | :--- |
| **Nominal (Serin)** | `2000 px` | `2.0x` | `.accurate` |
| **Fair / Düşük Güç Modu** | `1500 px` | `1.60x` | `.accurate` |
| **Serious / Critical (Sıcak)** | `1280 px` | `1.35x` | `.fast` |

Çıkarılan OCR token'ları belge kimliğine göre önbelleğe alınır; aynı PDF tekrar açıldığında sıfır bekleme ile yüklenir.

---

## 4. Sıfır-Annotation PDF Vurgulama (`PDFKitContainerView.swift`)

Standart `PDFAnnotation` eklemek/silmek her kelimede PDF sayfasının yeniden çizilmesine ve kare atlamasına (hitch) yol açar. t'Lectio bunun yerine PDFKit üzerine binen özel bir `CALayer` katmanı kullanır; kullanıcı sayfayı elle kaydırdığında 3 saniyelik manuel kaydırma koruması otomatik kaydırmayı nazikçe duraklatır.
