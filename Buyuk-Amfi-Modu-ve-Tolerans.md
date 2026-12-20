<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Amphitheater-Mode-and-Tolerance) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Modo-Gran-Auditorio-y-Tolerancia)

</div>

---
# 🏛️ Büyük Amfi Modu (900+ Kişi) ve Tolerans

> [!TIP]
> Büyük Amfi Modu diğer kişisel ayarlarını bozmaz: açıldığında mevcut ayarlarının anlık yedeğini alır, kapattığında tüm tercihlerini birebir geri yükler.

## 🔄 Otomatik Devreye Giren Amfi Profili

| Bileşen | Standart Mod | Büyük Amfi Modu (900+ Kişi) |
| :--- | :---: | :---: |
| **Uzak Ses Kazancı (AGC)** | Kapalı / Dengeli (`5.5x`) | Ultra Uzak (`8.5x`) + Donanımsal Gürültü Bastırma |
| **İleri Bakış & Resync** | `6–14` kelime | `20` kelime + Geniş Resync Aktif |
| **Eşleşme Eşiği / Atlama** | Kullanıcı tercihi | `0.70` eşik · `4` kelime atlama · `6.0 sn` PDF dışı bekleme |
| **Tetik / İsim Tamponu** | `6.0 sn` / `24 kelime` | `10.0 sn` / `36 kelime` + `phoneticSimilarity >= 0.78` |
| **Titreşim & Uyarı Bandı** | Tekil uyarı · `6.0 sn` | **4 darbeli** titreşim · `8.0 sn` kalıcı bant |

## 🎚️ Özelleştirilebilir Tolerans Çubukları

**Ayarlar → Ses, Dil ve Erişilebilirlik → Özelleştirilebilir Tolerans** ekranından:
- **Hazır Ön Ayarlar:** `Sıkı`, `Dengeli`, `Maksimum`, `Amfi`
- **Modüller:** Harf Karışıklığı, Fonetik Telaffuz Desteği, Kelime Atlama Koruması (`1–4` kelime)
- **Çubuklar:** **Eşleşme Eşiği** (`%65 – %92`) ve **PDF Dışı Konuşma Gecikmesi** (`2 – 8 sn`)
