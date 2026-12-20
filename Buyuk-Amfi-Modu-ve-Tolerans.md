<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Amphitheater-Mode-and-Tolerance) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Modo-Gran-Auditorio-y-Tolerancia)

</div>

---
# 🏛️ Büyük Amfi Modu (900+ Kişi) ve Tolerans Mimarisi

900+ kişilik yüksek tavanlı üniversite amfilerinde iki temel akustik sorun oluşur: **yüksek reverberasyon (yankı süresi RT60 > 1.5 sn)** ve **düşük sinyal-gürültü oranı (SNR)**. Büyük Amfi Modu, çekirdek algoritmaları bozmadan bu ortam için özel bir üst profil uygular.

## 🔄 Geri Alınabilir Anlık Görüntü (Snapshot/Restore) Mimarisi

`ReaderViewModel.setAmphitheaterMode(_:)` açıldığında:
1. Kullanıcının mevcut `AppSettings` yapılandırmasını JSON olarak `UserDefaults` içine yedekler.
2. Aşağıdaki amfi parametrelerini atomik olarak devreye alır:
   - `classroomModeEnabled = true`, `classroomSensitivity = .ultraDistant` (`8.5x` AGC)
   - `enableHardwareNoiseSuppression = true`
   - `speechTolerance = .articulatory` + özel amfi profili (`maxSkippedWords = 4`, `strictnessLevel = 0.70`, `offTextDelaySeconds = 6.0`)
   - `wideResyncEnabled = true`, `lookaheadWindowSize = 20`, `keepScreenAwake = true`
   - Deepgram / Gemini anahtarı kayıtlıysa otomatik olarak en yüksek doğruluklu katmanları etkinleştirir.
3. Mod kapatıldığında yedeklenen kişisel ayarlar birebir geri yüklenir.

## 🔔 Akıllı Sıra ve İsim Uyarısı (`ReaderViewModel+TurnAlerts.swift`)

| Parametre | Standart Mod | Büyük Amfi Modu (900+ Kişi) |
| :--- | :---: | :---: |
| **Kayan Tetik Tamponu** | `6.0 sn` / `24 kelime` | `10.0 sn` / `36 kelime` |
| **Fonetik Kurtarma Eşiği** | Tam / yakın eşleşme | `phoneticSimilarity >= 0.78` |
| **Titreşim Deseni** | Tekil güçlü uyarı | **4 darbeli** titreşim serisi |
| **Uyarı Bandı Süresi** | `6.0 sn` | `8.0 sn` |
| **PDF Dışı Konuşma Desteği** | Aktif (+ isteğe bağlı Gemini) | Aktif (+ genişletilmiş amfi ipuçları) |

## 🎚️ Özelleştirilebilir Tolerans Çubukları

**Ayarlar → Ses, Dil ve Erişilebilirlik → Özelleştirilebilir Tolerans** ekranında:
- **Hazır Ön Ayarlar:** `Sıkı`, `Dengeli`, `Maksimum`, `Amfi`
- **Modüller:** Harf Karışıklığı, Fonetik Telaffuz Desteği, Kelime Atlama Koruması (`1–4` kelime)
- **Hassasiyet Çubukları:** **Eşleşme Eşiği** (`%65 – %92`) ve **PDF Dışı Konuşma Gecikmesi** (`2 – 8 sn`)
