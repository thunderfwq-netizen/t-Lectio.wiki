<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Ses-Motorlari-ve-Maliyet-Analizi) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Speech-Engines-and-Cost-Analysis) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# 🎙️ Motores de Voz, Protocolos y Análisis de Costes

t'Lectio integra **2 motores locales de Apple** y **7 proveedores STT en la nube** bajo `SpeechPipelineCoordinator`. Si la conexión en la nube se interrumpe, el sistema cambia automáticamente a **Apple Speech** sin detener la sesión.

## 📊 Matriz Técnica y Económica de los 9 Motores

| Motor | Protocolo de Flujo | Crédito / Cuota Gratuita | Tarifa Est. Tras Cuota | Coste por 100 h de Clase | Escenario Ideal |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Apple Nueva Gen (iOS 26/27)** | En el dispositivo (`SpeechAnalyzer`) | Gratuito ilimitado | $0,00 / h | **$0** | Clases sin conexión, privacidad total |
| **Apple Clásico (iOS 16+)** | En el dispositivo (`SFSpeechRecognizer`) | Gratuito ilimitado | $0,00 / h | **$0** | Amplia compatibilidad iOS sin red |
| **Deepgram Nova-3 (Pro)** | WebSocket en tiempo real | $200 único (~690 h) | ~$0,29 / h | **~$29** | Latencia mínima + palabras clave del PDF |
| **Speechmatics (Linden/Melia)** | WebSocket en tiempo real (UE) | $100 único (~330–500 h) | ~$0,25 / h | **~$25** | Acentos marcados y aulas con eco |
| **AssemblyAI (3.7 Realtime)** | WebSocket en tiempo real | $50 único (~166 h, sin tarjeta) | ~$0,30 / h | **~$30** | Prueba rápida sin tarjeta de crédito |
| **Gladia (Servidor UE)** | HTTP Init → WebSocket V2 (UE) | €50 gratis (~73–130 h) | ~$0,42 / h | **~$42** | Servidores en la UE y multilingüe fluido |
| **Google Cloud STT** | HTTP por fragmentos (`LINEAR16`) | 60 min/mes + $300 (~312 h) | ~$0,96 / h | **~$96** | Usuarios con saldo existente en GCP |
| **Azure AI Speech** | WAV HTTP por fragmentos (Región) | 5 h/mes gratis (plan F0) | ~$1,00 / h | **~$100** | Uso mensual regular gratuito (<5 h/mes) |
| **ElevenLabs Scribe** | WebSocket en tiempo real | 10.000 créditos/mes (~25–30 min/mes) | ~$0,22 / h | **~$22** | Alta precisión + consulta de saldo en vivo |

> **Nota de Cuota Gratuita:** Sumando los créditos iniciales de Deepgram, Speechmatics, AssemblyAI, Gladia y Google Cloud se obtienen **más de 1.600 horas** gratuitas de transcripción en vivo.

---

## 🔑 Gestión de Claves y Límite de Gasto (`CloudSTTUsageStore.swift`)

- **Ajustes → Conexiones, Claves y Demo** muestra únicamente el campo de clave del motor activo, una guía de 1 línea, enlace directo a la consola oficial y botón **Pegar**.
- El tiempo de escucha se registra segundo a segundo por motor para mostrar coste estimado en `$`, progreso de cuota gratuita y límite personalizado de aviso.
- **ElevenLabs Scribe** permite consultar el crédito restante en directo mediante `/v1/user/subscription`; los demás proveedores incluyen enlace directo a su panel de facturación.
