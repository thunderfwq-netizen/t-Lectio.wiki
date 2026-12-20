<div align="center">

[<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-tr.svg" width="16" height="11" alt="TR"> Türkçe](Ses-Motorlari-ve-Maliyet-Analizi) &nbsp;·&nbsp; **<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-gb.svg" width="16" height="11" alt="EN"> English** &nbsp;·&nbsp; [<img src="https://raw.githubusercontent.com/thunderfwq-netizen/t-Lectio/main/.github/assets/flag-es.svg" width="16" height="11" alt="ES"> Español](ES-Motores-de-Voz-y-Analisis-de-Costes)

</div>

---
# 🎙️ Speech Engines, Protocols & Cost Analysis

t'Lectio unifies **2 on-device Apple engines** and **7 live cloud STT providers** behind `SpeechPipelineCoordinator`. If any cloud connection drops mid-lecture, the pipeline automatically falls back to **Apple Speech** without stopping tracking.

## 📊 9-Engine Technical & Cost Matrix

| Engine | Streaming Protocol | Free Credit / Quota | Est. Rate After Free Tier | Cost per 100 Lecture Hours | Best Use Case |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Apple Next-Gen (iOS 26/27)** | On-device (`SpeechAnalyzer`) | Unlimited free | $0.00 / hr | **$0** | Offline lectures, maximum privacy |
| **Apple Classic (iOS 16+)** | On-device (`SFSpeechRecognizer`) | Unlimited free | $0.00 / hr | **$0** | Broad iOS compatibility, offline |
| **Deepgram Nova-3 (Pro)** | Real-time WebSocket | $200 one-time (~690 hrs) | ~$0.29 / hr | **~$29** | Ultra-low latency + PDF `keyterm` boosting |
| **Speechmatics (Linden/Melia)** | Real-time WebSocket (EU) | $100 one-time (~330–500 hrs) | ~$0.25 / hr | **~$25** | Strong accent & reverberant hall accuracy |
| **AssemblyAI (3.7 Realtime)** | Real-time WebSocket | $50 one-time (~166 hrs, no card) | ~$0.30 / hr | **~$30** | Fast cloud trial without credit card |
| **Gladia (EU Server)** | HTTP Init → V2 WebSocket (EU) | €50 free (~73–130 hrs) | ~$0.42 / hr | **~$42** | EU data residency & smooth multilingual |
| **Google Cloud STT** | Chunked HTTP (`LINEAR16`) | 60 min/mo + $300 (~312 hrs) | ~$0.96 / hr | **~$96** | Users with existing GCP credits |
| **Azure AI Speech** | Chunked WAV HTTP (Region) | 5 hrs/mo free (F0 tier) | ~$1.00 / hr | **~$100** | Recurring monthly light usage (<5 hrs/mo) |
| **ElevenLabs Scribe** | Real-time WebSocket | 10,000 credits/mo (~25–30 min/mo) | ~$0.22 / hr | **~$22** | High accuracy + in-app live credit check |

> **Free-Tier Insight:** Combining one-time signup credits across Deepgram, Speechmatics, AssemblyAI, Gladia, and Google Cloud yields **over 1,600 hours** of free live cloud transcription.

---

## 🔑 Single-Engine Key UX & Live Spend Limit (`CloudSTTUsageStore.swift`)

- **Settings → Connections, Keys, and Demo** displays **only the currently selected engine's** key input, a 1-line guide, a 1-tap **Open Official Key Page** link, and a **Paste** button.
- Listening duration is tracked live every second per engine to compute estimated `$` spend, free-tier progress, and custom `$` alert limits.
- **ElevenLabs Scribe** supports live balance queries via `/v1/user/subscription`; all other cloud engines include a 1-tap **Billing / Quota Dashboard** link.
