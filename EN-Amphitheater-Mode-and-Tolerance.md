<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Buyuk-Amfi-Modu-ve-Tolerans) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Modo-Gran-Auditorio-y-Tolerancia)

</div>

---
# 🏛️ Large Amphitheater Mode (900+ Seats) & Tolerance

> [!TIP]
> Large Amphitheater Mode never overwrites your personal setup permanently: enabling it saves a JSON snapshot of your `AppSettings`, and disabling it restores every setting automatically.

## 🔄 Standard vs. Large Amphitheater Profile

| Component | Standard Mode | Large Amphitheater Mode (900+ Seats) |
| :--- | :---: | :---: |
| **Distant Audio Gain (AGC)** | Off / Balanced (`5.5x`) | Ultra-Distant (`8.5x`) + Hardware Noise Suppression |
| **Lookahead & Resync** | `6–14` words | `20` words + Wide Resync Enabled |
| **Match Threshold / Skip** | User-configured | `0.70` threshold · `4` word skips · `6.0 s` off-text delay |
| **Trigger / Name Buffer** | `6.0 s` / `24 words` | `10.0 s` / `36 words` + `phoneticSimilarity >= 0.78` |
| **Haptics & Alert Banner** | Single alert · `6.0 s` | **4-pulse** haptic burst · `8.0 s` persistent banner |
