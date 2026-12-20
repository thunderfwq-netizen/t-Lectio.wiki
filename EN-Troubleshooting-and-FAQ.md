<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Sorun-Giderme-ve-SSS) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Solucion-de-Problemas-y-FAQ)

</div>

---
# 🛠️ Troubleshooting & FAQ

<details open>
<summary><b>📄 How are scanned (image-only) PDFs handled?</b></summary>
<br/>
Built-in <b>Vision OCR</b> runs automatically on pages without a text layer and adapts resolution to iPhone thermal and battery conditions. Unreadable pages offer manual text entry or skip options.
</details>

<details>
<summary><b>📡 What happens if my internet drops during cloud STT?</b></summary>
<br/>
<code>SpeechPipelineCoordinator</code> automatically falls back to on-device <b>Apple Speech</b> without interrupting your reading session.
</details>

<details>
<summary><b>🗣️ What if the speaker digresses from the PDF?</b></summary>
<br/>
<code>WordMatcherEngine</code> enters <code>offTextSpeech</code>, keeps the highlight steady, and automatically re-locks when the speaker returns to the text.
</details>

<details>
<summary><b>💾 How do I transfer my data to a new iPhone?</b></summary>
<br/>
Export a single JSON backup from <b>Settings → Data &amp; Backup</b> and import it on your new device. API keys are intentionally excluded from backups for security.
</details>
