<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Home) &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English](EN-Home) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español**

</div>

---
# Documentación Técnica y Wiki de t'Lectio

**t'Lectio** es un asistente nativo de iOS (SwiftUI / iOS 18+) de seguimiento de PDF por voz en tiempo real, diseñado para clases universitarias, auditorios de más de 900 personas, seminarios y lecturas académicas extensas — con alineación fonética en vivo, OCR adaptable a la temperatura y alertas de turno en segundo plano.

## 📚 Mapa de la Documentación

| Guía | Contenido |
| :--- | :--- |
| **[🧭 Arquitectura y DSP de Audio](ES-Arquitectura-y-DSP-de-Audio)** | Cadena DSP de aula de 4 etapas (Biquad/AGC), máquina de estados `WordMatcherEngine`, Vision OCR adaptable y capa `CALayer` sin anotaciones |
| **[🎙️ Motores de Voz y Costes](ES-Motores-de-Voz-y-Analisis-de-Costes)** | Comparativa técnica de los 9 motores STT (protocolos, créditos gratuitos, coste por 100 h de clase) + pantalla de clave única y control de gasto |
| **[🏛️ Modo Gran Auditorio y Tolerancia](ES-Modo-Gran-Auditorio-y-Tolerancia)** | Diseño acústico para salas de 900+ personas, arquitectura de respaldo/restauración de ajustes, búfer fonético de 10 s / 36 palabras y barras de tolerancia |
| **[🔒 Seguridad, Privacidad y Pruebas](ES-Seguridad-Privacidad-y-Pruebas)** | Modelo de seguridad en `iOS Keychain`, arquitectura offline-first, 13 suites de pruebas unitarias + UI y CI/CD con CodeQL |
| **[🛠️ Solución de Problemas y FAQ](ES-Solucion-de-Problemas-y-FAQ)** | PDFs escaneados (OCR), Tarjeta pequeña (PiP), respaldo automático ante desconexiones y preguntas frecuentes |

## ⚡ Resumen de la Arquitectura del Código

| Capa | Archivos | Componentes Principales |
| :--- | :---: | :--- |
| **Audio y Streaming (`Audio/`)** | 8 archivos | `ClassroomAudioProcessor`, `SpeechPipelineCoordinator`, `DeepgramWebSocketService`, `CloudSTTStreamingService`, `PiPMiniCardManager` |
| **Núcleo y Analítica (`Core/`)** | 14 archivos | `WordMatcherEngine` (799 líneas), `PDFExtractor` (605 líneas), `LearningIntelligenceStore`, `SpeechArticulationEngine`, `VisionOCRService`, `CloudSTTUsageStore` |
| **Estado e Interfaz (`ViewModels/` + `Views/`)** | 16 archivos | `ReaderViewModel` (+3 extensiones modulares), `PDFKitContainerView`, `SettingsSheet`, `LearningIntelligenceView`, `StealthDiagnosticsHUD` |
| **Calidad y Pruebas (`PDFTakipTests/` + `UITests`)** | 14 suites | 13 suites de pruebas unitarias y de fiabilidad + automatización de interfaz |
