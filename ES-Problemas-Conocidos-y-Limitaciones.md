# Problemas Conocidos y Limitaciones

> 🌍 [Türkçe](Bilinen-Sorunlar-ve-Sinirlamalar) · [English](EN-Known-Issues-and-Limitations) · [Español](ES-Problemas-Conocidos-y-Limitaciones)

Por transparencia técnica, las limitaciones actuales de plataforma y del proyecto se detallan a continuación:

| Área | Limitación / Comportamiento | Mitigación / Plan |
|------|-----------------------------|-------------------|
| **Apple STT Clásico (Límite 60 s)** | iOS corta sesiones de `SFSpeechRecognizer` cada ~60 segundos. | `SpeechRecognizerService` rota automáticamente a los ~50 s; iOS 26/27 prioriza `SpeechAnalyzer`. |
| **Idioma de la Interfaz** | La interfaz está actualmente en **turco** (el reconocimiento admite 7 idiomas). | Se planea añadir `Localizable.xcstrings` en próximas versiones. |
| **Apple ID Gratuito / Sideloadly** | La firma gratuita caduca cada 7 días y no admite entitlements de pago. | La arquitectura PiP de objetivo único funciona sin cuenta de pago; activa Wi-Fi Automatic Refresh. |
| **PDFs Escaneados** | Los PDFs sin capa de texto requieren Vision OCR local en la primera apertura. | Los tokens OCR se guardan en caché local (`PDFExtractor`) para aperturas instantáneas. |
| **Auditorios Muy Ruidosos** | La precisión del STT local disminuye en entornos con mucha reverberación. | Activa **Modo Gran Auditorio (900+)** junto a Deepgram Nova-3, Speechmatics o AssemblyAI. |
| **Validación en iPhone Físico** | **18/19 escenarios** verificados en iPhone 15 físico (iOS 27.0): 25 min en segundo plano/PiP, Siri, llamadas, Bluetooth, Modo Avión, OCR y copia JSON; el flujo de pago de Google Cloud STT requiere tarjeta (#17 PARCIAL). | Seguimiento en `DEVICE_TEST_MATRIX.md`. |
