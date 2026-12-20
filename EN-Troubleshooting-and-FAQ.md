<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Sorun-Giderme-ve-SSS) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Solucion-de-Problemas-y-FAQ)

</div>

---
# 🛠️ Troubleshooting & FAQ

### Do scanned (image-only) PDFs work?
Yes. **Vision OCR** runs automatically when a page has no embedded text layer, adapting resolution to iPhone thermal and battery state. Individual unreadable pages offer manual text entry or skip options.

### What happens if my internet drops while using a cloud engine?
`SpeechPipelineCoordinator` automatically switches to **Apple Speech** in the background without stopping the session.

### Does tracking break when the speaker goes off-script?
No. `WordMatcherEngine` transitions to `offTextSpeech`, holds the highlight steady, and automatically re-locks when the speaker returns to the PDF text.

### What is the Stealth Diagnostics HUD?
A draggable developer telemetry strip showing live RAM, FPS, frame hitches, thermal state, active STT engine tag (`DG-EU`, `SM-RT`, `AAI-3`, `EL-SCR`, etc.), and match latency in milliseconds, with one-tap JSON export.

### How do I move my data to a new iPhone?
Export a single JSON backup from **Settings → Data & Backup** and import it on the new device. *(API keys are intentionally excluded from backups for security.)*
