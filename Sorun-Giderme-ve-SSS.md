<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Troubleshooting-and-FAQ) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Solucion-de-Problemas-y-FAQ)

</div>

---
# 🛠️ Sorun Giderme ve Sık Sorulan Sorular

### 1. Taranmış (görüntü) PDF'ler çalışıyor mu?
Evet. Metin katmanı olmayan sayfalarda **Vision OCR** otomatik devreye girer. El yazısı veya çok düşük çözünürlük nedeniyle okunamayan tekil sayfalar için manuel metin ekleme veya sayfayı atlama penceresi açılır.

### 2. Bulut motorunda internet koparsa ne olur?
`SpeechPipelineCoordinator`, bağlantı koptuğunda oturumu kapatmaz; mikrofondan gelen akışı kesmeden otomatik olarak **Apple Speech** yedek motoruna geçirir ve durum bandında bilgi verir.

### 3. Konuşmacı PDF dışına çıkıp sohbet ederse vurgu kayar mı?
Hayır. `WordMatcherEngine` eşleşme bulamadığında `offTextSpeech` durumuna geçip vurguyu sabitler. Konuşmacı metne döndüğünde otomatik yakalar.

### 4. Arka planda (başka uygulamadayken) takip ve sıra uyarısı çalışır mı?
Evet. **Küçük Kart (PiP)** açıkken başka uygulamalarda gezinirken akışı izleyebilir, adın veya tetik kelimen duyulduğunda titreşim ve yerel bildirimle tek dokunuşta metne dönebilirsin.

### 5. Gizli Performans/Telemetri şeridi (Stealth HUD) nedir?
Geliştirici ve canlı testler için RAM, FPS, frame hitch, ısı durumu, aktif ses motoru kısaltması (`DG-EU`, `SM-RT`, `AAI-3`, `EL-SCR` vb.) ve eşleştirme gecikmesini milisaniye cinsinden gösteren sürüklenebilir teşhis şerididir; JSON olarak panoya kopyalanabilir.

### 6. Verilerimi yeni bir iPhone'a nasıl taşırım?
**Ayarlar → Veri ve Yedekleme** bölümünden tüm okuma geçmişini, kelime defterini, `t'Lectio Intelligence` istatistiklerini ve tercihlerini tek bir JSON dosyası olarak dışa aktarıp yeni cihazda geri yükleyebilirsin. *(Güvenlik nedeniyle API anahtarları yedek dosyasına dahil edilmez.)*
