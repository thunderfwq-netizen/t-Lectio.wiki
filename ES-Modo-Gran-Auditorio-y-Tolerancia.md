<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Buyuk-Amfi-Modu-ve-Tolerans) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Amphitheater-Mode-and-Tolerance) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🏛️ Modo Gran Auditorio (900+ Personas) y Tolerancia

> [!TIP]
> El Modo Gran Auditorio nunca sobrescribe tus preferencias de forma permanente: guarda una copia JSON de `AppSettings` al activarse y la restaura exactamente al desactivarse.

## 🔄 Perfil Estándar vs. Gran Auditorio

| Componente | Modo Estándar | Modo Gran Auditorio (900+ Personas) |
| :--- | :---: | :---: |
| **Ganancia Lejana (AGC)** | Desactivada / Equilibrada (`5.5x`) | Ultralejana (`8.5x`) + Supresión de Ruido |
| **Lookahead y Resync** | `6–14` palabras | `20` palabras + Resincronización Amplia |
| **Umbral / Omisión** | Preferencia del usuario | Umbral `0.70` · `4` omisiones · `6.0 s` fuera de texto |
| **Búfer de Disparo** | `6.0 s` / `24 palabras` | `10.0 s` / `36 palabras` + `phoneticSimilarity >= 0.78` |
| **Vibración y Banner** | Alerta única · `6.0 s` | **Ráfaga de 4 pulsos** · `8.0 s` de banner |
