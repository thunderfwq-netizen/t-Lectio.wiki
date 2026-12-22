<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Ses-Motorlari-ve-Maliyet-Analizi) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Speech-Engines-and-Cost-Analysis) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🎙️ Motores de Voz, Protocolos y Análisis de Costes

> [!IMPORTANT]
> La renovada pantalla **Ajustes → Servicios y API** incluye un resumen de **Estado de Conexión** en 3 tarjetas (Motor de Voz, IA de Palabras, IA de Turno), tarjeta Keychain desplegable para el motor STT activo, tarjetas acordeón para **Google Gemini / Groq / Cloudflare Workers AI** y la cadena de respaldo **Groq → Cloudflare → Gemini**.

## 📊 Matriz Técnica y Económica de los 9 Motores

| Motor | Protocolo | Cuota / Crédito Gratuito | Tarifa Est. | Coste 100 h Clase | Fortaleza Principal |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Apple Nueva Gen** | Local (`SpeechAnalyzer`) | Gratuito ilimitado | $0,00 / h | **$0** | Sin conexión, privacidad máxima |
| **Apple Clásico** | Local (`SFSpeechRecognizer`) | Gratuito ilimitado | $0,00 / h | **$0** | Amplia compatibilidad iOS |
| **Deepgram Nova-3** | WebSocket en tiempo real | $200 (~690 h) | ~$0,29 / h | **~$29** | Latencia mínima + palabras clave |
| **Speechmatics** | WebSocket en tiempo real (UE) | $100 (~330–500 h) | ~$0,25 / h | **~$25** | Acentos y salas con eco |
| **AssemblyAI 3.7** | WebSocket en tiempo real | $50 (~166 h, sin tarjeta) | ~$0,30 / h | **~$30** | Prueba rápida sin tarjeta |
| **Gladia (UE)** | HTTP Init → WebSocket V2 | €50 (~73–130 h) | ~$0,42 / h | **~$42** | Servidores UE y multilingüe |
| **Google Cloud STT** | HTTP por fragmentos | 60 min/mes + $300 (~312 h) | ~$0,96 / h | **~$96** | Ideal con créditos GCP |
| **Azure AI Speech** | WAV HTTP (Región) | 5 h/mes (plan F0) | ~$1,00 / h | **~$100** | Renovación gratuita mensual |
| **ElevenLabs Scribe** | WebSocket en tiempo real | 10.000 créditos/mes (~25–30 min) | ~$0,22 / h | **~$22** | Consulta de crédito en vivo |

> [!TIP]
> Combinando los créditos iniciales de Deepgram, Speechmatics, AssemblyAI, Gladia y Google Cloud se superan las **1.600 horas** gratuitas de transcripción en vivo.

---
> **Última actualización:** Diciembre 2026 — Las tarifas pueden cambiar; consulta los precios vigentes en las páginas oficiales:
> [Deepgram](https://deepgram.com/pricing) · [Speechmatics](https://www.speechmatics.com/pricing) · [AssemblyAI](https://www.assemblyai.com/pricing) · [Google Cloud STT](https://cloud.google.com/speech-to-text/pricing) · [Gladia](https://www.gladia.io/pricing) · [Azure AI Speech](https://azure.microsoft.com/pricing/details/cognitive-services/speech-services/) · [ElevenLabs](https://elevenlabs.io/pricing)
