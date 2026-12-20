<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Buyuk-Amfi-Modu-ve-Tolerans) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Modo-Gran-Auditorio-y-Tolerancia)

</div>

---
# 🏛️ Large Amphitheater Mode (900+ Seats) & Tolerance

Large 900+ seat lecture halls introduce long reverberation times (`RT60 > 1.5s`) and low signal-to-noise ratios. **Large Amphitheater Mode** is an independent toggle designed specifically for these acoustics without modifying core engines.

## 🔄 Reversible Snapshot / Restore Architecture

When `ReaderViewModel.setAmphitheaterMode(true)` is enabled:
1. Your current `AppSettings` are serialized as a JSON snapshot into `UserDefaults`.
2. Amphitheater parameters activate atomically:
   - `classroomModeEnabled = true`, `classroomSensitivity = .ultraDistant` (`8.5x` AGC)
   - `enableHardwareNoiseSuppression = true`
   - `speechTolerance = .articulatory` + tuned amphitheater values (`maxSkippedWords = 4`, `strictnessLevel = 0.70`, `offTextDelaySeconds = 6.0`)
   - `wideResyncEnabled = true`, `lookaheadWindowSize = 20`, `keepScreenAwake = true`
3. Turning the mode off restores your exact previous personal settings.

## 🔔 Smart Turn & Name Alert Comparison

| Parameter | Standard Mode | Large Amphitheater Mode (900+ Seats) |
| :--- | :---: | :---: |
| **Rolling Trigger Buffer** | `6.0 s` / `24 words` | `10.0 s` / `36 words` |
| **Phonetic Rescue Threshold** | Exact / close match | `phoneticSimilarity >= 0.78` |
| **Haptic Pattern** | Single strong alert | **4-pulse** haptic burst |
| **Alert Banner Duration** | `6.0 s` | `8.0 s` |
