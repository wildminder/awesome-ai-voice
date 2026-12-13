---
release_date: "December 9, 2026"
model_name: "Odesa-1 Pro"
category: "asr"
summary: "Spero AI — flagship STT system with three learned arbiters and confusion-network fusion, #1 open-weight on the Hugging Face Open ASR Leaderboard and #1 overall on its held-out private audio benchmark, with real-time WebSocket streaming."
slug: "odesa-1-pro"
---

# Odesa-1 Pro

Odesa-1 Pro is Spero AI's flagship speech-to-text system. It combines diverse open-weight acoustic front-end streams with three learned neural arbiters and weighted confusion-network decoding (WCN-ROVER plus MC-MBR). The primary arbiter is a 26.6B-A3.8B mixture-of-experts model trained by Spero, supported by a 2.04B Qwen3-ASR arbiter, a 33.7B Nemotron-3.5 stream for long-form and stream handling, and a 36-language Gemma-4-E4B arbiter for multilingual and code-switched speech. On the Hugging Face Open ASR Leaderboard v1.18.2 it is the #1 open-weight system and #3 overall at 4.96% WER; on the held-out Private Audio benchmark it is #1 overall at 6.90% WER, sweeping all three accent and speech groupings. It supports batch, REST, server-sent events and real-time WebSocket streaming at roughly 24 ms. Weights and pipeline code are CC BY-NC 4.0; upstream front-end streams keep their own licenses.

## Links

- HuggingFace: https://huggingface.co/SperoAI/odesa-1-pro
- Website: https://spero.audio
- Benchmark: https://huggingface.co/spaces/hf-audio/open_asr_leaderboard
- Successor: https://huggingface.co/SperoAI/odesa-1-fast

## Features

- voice_cloning: no
- asr: yes
- languages: English plus 36-language and code-switching arbiter
- streaming: yes (real-time WebSocket at about 24 ms)
- license: CC BY-NC 4.0 (weights and pipeline; upstream streams keep their licenses)
- architecture: multi-stream front ends, three neural arbiters, WCN-ROVER and MC-MBR decoding
- primary_arbiter: 26.6B total / 3.8B active MoE in 16 BF16 safetensors
- secondary_arbiters: 2.04B Qwen3-ASR cross-architecture, 33.7B Nemotron-3.5 WiSE-FT, Gemma-4-E4B multilingual WiSE-FT
- open_asr_leaderboard: #1 open-weight, #3 overall at 4.96% WER, v1.18.2
- held_out_private_audio: 6.90% WER, #1 overall and #1 in all 3 groupings
- api: drop-in OpenAI-compatible REST, SSE and `/v1/audio/stream` WebSocket server
- serving: vLLM plugin for the 26.6B MoE architecture
- commercial_use: hosted API available; commercial self-hosting requires a separate license

## Comparison

- languages: English plus 36
- streaming: ✅
- license: CC BY-NC 4.0

## Innovation

Rather than betting on one acoustic model, Odesa-1 Pro runs several heterogeneous front ends and lets learned arbiters resolve disagreements through weighted confusion-network fusion. Publishing the orchestration and fusion code makes the multi-system design inspectable, and the separate English, streamed, long-form and multilingual arbiters show where specialization is worth the serving cost.
