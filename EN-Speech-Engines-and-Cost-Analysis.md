<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Ses-Motorlari-ve-Maliyet-Analizi) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Motores-de-Voz-y-Analisis-de-Costes)

</div>

---
# 🎙️ Speech Engines, Protocols & Cost Analysis

> [!IMPORTANT]
> The redesigned **Settings → Services & API** screen features a 3-tile **Connection Status** header (Speech Engine, Word AI, Turn AI), a collapsible Keychain card for the active cloud STT engine, accordion cards for **Google Gemini / Groq / Cloudflare Workers AI**, and a live **Groq → Cloudflare → Gemini** failover chain.

## 📊 9-Engine Technical & Economic Matrix

| Engine | Protocol | Free Credit / Quota | Est. Rate After Free | Cost per 100 Lecture Hrs | Key Strength |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Apple Next-Gen** | On-device (`SpeechAnalyzer`) | Unlimited free | $0.00 / hr | **$0** | Offline, zero latency, full privacy |
| **Apple Classic** | On-device (`SFSpeechRecognizer`) | Unlimited free | $0.00 / hr | **$0** | Broad iOS compatibility |
| **Deepgram Nova-3** | Real-time WebSocket | $200 (~690 hrs) | ~$0.29 / hr | **~$29** | Ultra-low latency + PDF `keyterm` boosting |
| **Speechmatics** | Real-time WebSocket (EU) | $100 (~330–500 hrs) | ~$0.25 / hr | **~$25** | Heavy accents & reverberant hall accuracy |
| **AssemblyAI 3.7** | Real-time WebSocket | $50 (~166 hrs, no card) | ~$0.30 / hr | **~$30** | Quick trial with no credit card required |
| **Gladia (EU)** | HTTP Init → V2 WebSocket | €50 (~73–130 hrs) | ~$0.42 / hr | **~$42** | EU data residency & smooth multilingual |
| **Google Cloud STT** | Chunked HTTP (`LINEAR16`) | 60 min/mo + $300 (~312 hrs) | ~$0.96 / hr | **~$96** | Ideal with existing GCP credits |
| **Azure AI Speech** | Chunked WAV HTTP (Region) | 5 hrs/mo (F0 tier) | ~$1.00 / hr | **~$100** | Renews automatically every month |
| **ElevenLabs Scribe** | Real-time WebSocket | 10,000 credits/mo (~25–30 min) | ~$0.22 / hr | **~$22** | In-app live balance check via API |

> [!TIP]
> Combining one-time signup credits across Deepgram, Speechmatics, AssemblyAI, Gladia, and Google Cloud provides **over 1,600 hours** of free live cloud transcription.

---
> **Last updated:** December 2026 — Provider rates may change; verify current tiers on official pricing pages:
> [Deepgram](https://deepgram.com/pricing) · [Speechmatics](https://www.speechmatics.com/pricing) · [AssemblyAI](https://www.assemblyai.com/pricing) · [Google Cloud STT](https://cloud.google.com/speech-to-text/pricing) · [Gladia](https://www.gladia.io/pricing) · [Azure AI Speech](https://azure.microsoft.com/pricing/details/cognitive-services/speech-services/) · [ElevenLabs](https://elevenlabs.io/pricing)
