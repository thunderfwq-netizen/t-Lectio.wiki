<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Buyuk-Amfi-Modu-ve-Tolerans) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Amphitheater-Mode-and-Tolerance) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🏛️ Modo Gran Auditorio (900+ Personas) y Tolerancia

Los auditorios universitarios de más de 900 plazas presentan alta reverberación (`RT60 > 1.5 s`) y baja relación señal-ruido. El **Modo Gran Auditorio** es un interruptor independiente diseñado para estas salas sin alterar el núcleo del sistema.

## 🔄 Arquitectura Reversible de Respaldo y Restauración

Al activar `ReaderViewModel.setAmphitheaterMode(true)`:
1. Guarda una copia JSON de tus `AppSettings` actuales en `UserDefaults`.
2. Aplica automáticamente el perfil de gran auditorio:
   - `classroomModeEnabled = true`, `classroomSensitivity = .ultraDistant` (`8.5x` AGC)
   - `enableHardwareNoiseSuppression = true`
   - `speechTolerance = .articulatory` con parámetros optimizados (`maxSkippedWords = 4`, `strictnessLevel = 0.70`, `offTextDelaySeconds = 6.0`)
   - `wideResyncEnabled = true`, `lookaheadWindowSize = 20`, `keepScreenAwake = true`
3. Al desactivarlo, restaura exactamente tus ajustes personales previos.

## 🔔 Comparativa de Alertas de Turno

| Parámetro | Modo Estándar | Modo Gran Auditorio (900+ Personas) |
| :--- | :---: | :---: |
| **Búfer Deslizante de Disparo** | `6.0 s` / `24 palabras` | `10.0 s` / `36 palabras` |
| **Umbral de Rescate Fonético** | Coincidencia exacta/cercana | `phoneticSimilarity >= 0.78` |
| **Patrón Háptico** | Alerta única | **Ráfaga de 4 pulsos** |
| **Duración del Banner** | `6.0 s` | `8.0 s` |
