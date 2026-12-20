<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Sorun-Giderme-ve-SSS) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Troubleshooting-and-FAQ) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🛠️ Solución de Problemas y Preguntas Frecuentes

### ¿Funcionan los PDF escaneados (solo imagen)?
Sí. **Vision OCR** se activa automáticamente cuando una página carece de capa de texto, adaptando la resolución al estado térmico y la batería del iPhone.

### ¿Qué ocurre si se cae Internet al usar un motor en la nube?
`SpeechPipelineCoordinator` cambia automáticamente a **Apple Speech** en segundo plano sin interrumpir el seguimiento.

### ¿Se pierde el seguimiento si el ponente improvisa fuera del PDF?
No. `WordMatcherEngine` entra en estado `offTextSpeech`, mantiene el resaltado estable y vuelve a fijarse automáticamente cuando el ponente retoma el texto.

### ¿Qué es el HUD de Diagnóstico Oculto (*Stealth Diagnostics HUD*)?
Una barra flotante arrastrable para pruebas en vivo que muestra RAM, FPS, *hitches*, temperatura, etiqueta del motor activo (`DG-EU`, `SM-RT`, `AAI-3`, `EL-SCR`, etc.) y latencia en milisegundos, con exportación JSON en un toque.

### ¿Cómo transfiero mis datos a otro iPhone?
Exporta una copia de seguridad JSON desde **Ajustes → Datos y Respaldo** e impórtala en el nuevo dispositivo. *(Por seguridad, las claves API no se incluyen en el archivo de respaldo.)*
