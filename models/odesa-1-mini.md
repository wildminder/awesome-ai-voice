---
release_date: "November 29, 2026"
model_name: "Odesa-1 Mini"
category: "asr"
summary: "Spero AI — 2.04B Apache-2.0 English ASR model in 3.8 GiB BF16 that runs on a laptop, ranks #1 among commercially permissive open-weight models on Open ASR MAIN-7 and reaches 583x batched RTFx on an L40S."
slug: "odesa-1-mini"
---

# Odesa-1 Mini

Odesa-1 Mini is a 2.04B-parameter Apache-2.0 English speech-to-text model from Spero AI / PatientDesk AI. Its BF16 weights are 3.8 GiB, small enough to run on a laptop, and it uses the standard `Qwen3ASRForConditionalGeneration` architecture with no custom vLLM plugin. Evaluated on all 75,544 official public English utterances (165.35 hours) across nine splits, it reaches 4.947% MAIN-7 average WER — the best commercially permissive standalone open-weight result in that comparison — and beats OpenAI gpt-transcribe, AssemblyAI Universal-3.5 Pro and ElevenLabs Scribe v2 outright. Batched throughput reaches 583.6x RTFx on one L40S with FP8 and CUDA graphs, transcribing an hour of audio in about 6.2 seconds. Single-clip latency is roughly 105–140 ms on an RTX PRO 6000. Zero benchmark audio or transcripts were used in training or distillation.

## Links

- HuggingFace: https://huggingface.co/SperoAI/odesa-1-mini
- Website: https://spero.patientdesk.ai
- Benchmark: https://huggingface.co/spaces/hf-audio/open_asr_leaderboard
- Successor: https://huggingface.co/SperoAI/odesa-1-pro

## Features

- voice_cloning: no
- asr: yes
- languages: English
- streaming: no (offline transcription)
- license: Apache-2.0
- parameters: 2.04B
- model_size: 3.8 GiB BF16 safetensors; about 10.8 GiB VRAM in vLLM FP8 with KV cache
- architecture: standard Qwen3ASRForConditionalGeneration, runs in vLLM with no custom plugin
- main_7_wer: 4.947%, #1 commercially permissive standalone open-weight model in the comparison
- throughput: 583.6x RTFx batched on one L40S, about 6.2 s per hour of audio
- latency: 105–140 ms p50 at concurrency 1 on RTX PRO 6000, about 255 ms on L40S
- evaluation: all 75,544 public English utterances / 165.35 h, official normalizer, zero test leakage

## Comparison

- languages: English
- streaming: ❌
- license: Apache-2.0

## Innovation

A 2B standard-architecture ASR model in under 4 GiB that beats much larger open models and several closed APIs on the same full public split set, while running unmodified in vLLM. The combination of small footprint, Apache-2.0 terms and 583x batched throughput makes it the practical laptop/tier-1-GPU option in the Odesa family.
