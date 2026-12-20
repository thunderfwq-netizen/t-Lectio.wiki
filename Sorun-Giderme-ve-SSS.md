<div align="center">

**<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Troubleshooting-and-FAQ) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Solucion-de-Problemas-y-FAQ)

</div>

---
# 🛠️ Sorun Giderme ve Sık Sorulan Sorular

<details open>
<summary><b>📄 Taranmış (görüntü) PDF'ler nasıl işlenir?</b></summary>
<br/>
Metin katmanı olmayan sayfalarda yerleşik <b>Vision OCR</b> otomatik çalışır ve cihaz ısısına göre çözünürlüğü uyarlar. Okunamayan tekil sayfalar için manuel metin ekleme veya sayfayı atlama seçeneği açılır.
</details>

<details>
<summary><b>📡 Bulut motorunda internet koparsa ne olur?</b></summary>
<br/>
<code>SpeechPipelineCoordinator</code> oturumu kapatmadan otomatik olarak cihaz içi <b>Apple Speech</b> yedek motoruna geçer.
</details>

<details>
<summary><b>🗣️ Konuşmacı PDF dışına çıkıp sohbet ederse vurgu bozulur mu?</b></summary>
<br/>
Hayır. <code>WordMatcherEngine</code> <code>offTextSpeech</code> durumuna geçip vurguyu sabitler ve konuşmacı metne döndüğünde otomatik yakalar.
</details>

<details>
<summary><b>🪟 Başka uygulamadayken sıra uyarısı çalışır mı?</b></summary>
<br/>
Evet. <b>Küçük Kart (PiP)</b> aktifken başka uygulamalarda gezinirken akışı takip edebilir, adın veya tetik kelimen duyulduğunda titreşim ve bildirimle tek dokunuşta geri dönebilirsin.
</details>

<details>
<summary><b>💾 Verilerimi yeni iPhone'a nasıl taşırım?</b></summary>
<br/>
<b>Ayarlar → Veri ve Yedekleme</b> üzerinden tek dosyalık JSON yedeğini dışa aktarıp yeni cihazda içe aktarabilirsin. Güvenlik gereği API anahtarları yedek dosyasına dahil edilmez.
</details>
