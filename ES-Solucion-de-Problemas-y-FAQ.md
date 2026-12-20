<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Sorun-Giderme-ve-SSS) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Troubleshooting-and-FAQ) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🛠️ Solución de Problemas y Preguntas Frecuentes

<details open>
<summary><b>📄 ¿Cómo se procesan los PDF escaneados?</b></summary>
<br/>
<b>Vision OCR</b> se ejecuta automáticamente cuando una página carece de capa de texto y ajusta la resolución según la temperatura y la batería del iPhone.
</details>

<details>
<summary><b>📡 ¿Qué pasa si se cae Internet con un motor en la nube?</b></summary>
<br/>
<code>SpeechPipelineCoordinator</code> cambia automáticamente a <b>Apple Speech</b> en el dispositivo sin interrumpir la sesión.
</details>

<details>
<summary><b>🗣️ ¿Qué ocurre si el ponente improvisa fuera del PDF?</b></summary>
<br/>
<code>WordMatcherEngine</code> pasa a <code>offTextSpeech</code>, mantiene estable el resaltado y vuelve a fijarse al regresar al texto.
</details>

<details>
<summary><b>💾 ¿Cómo paso mis datos a un iPhone nuevo?</b></summary>
<br/>
Exporta un respaldo JSON desde <b>Ajustes → Datos y Respaldo</b> e impórtalo en el nuevo dispositivo. Por seguridad, las claves API no se incluyen en el respaldo.
</details>
