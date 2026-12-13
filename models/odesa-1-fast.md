---
release_date: "November 29, 2026"
model_name: "Odesa-1 Fast"
category: "asr"
summary: "Spero AI — 26.6B-A3.8B Apache-2.0 English ASR MoE that set a 3.221% WER record on Artificial Analysis public splits, with 127 ms single-stream latency and 593x batched RTFx using speculative decoding."
slug: "odesa-1-fast"
---

# Odesa-1 Fast

Odesa-1 Fast is a 26.6B-total / 3.8B-active-parameter mixture-of-experts ASR model from Spero AI / PatientDesk AI, released under Apache-2.0. Evaluated on 100% of the 75,544 official public English utterances (165.35 hours) across nine splits with zero subsampling and no test leakage, it reaches 3.221% AA-PUB average WER — the best commercially permissive standalone open-weight result in the authors' comparison — and 5.233% MAIN-7. The model runs at 127.1 ms p50 single-stream latency on one RTX PRO 6000 and 592.8x RTFx batched on an H200 with lossless DFlash-15 speculative decoding. Weights are 49.7 GiB in BF16 and about 26.3 GiB in online FP8, fitting a single 80–96 GB GPU or a 48 GB L40S with FP8. The repository includes custom vLLM code and a DFlash plugin.

## Links

- HuggingFace: https://huggingface.co/SperoAI/odesa-1-fast
- Website: https://spero.patientdesk.ai
- Benchmark: https://huggingface.co/spaces/hf-audio/open_asr_leaderboard
- Successor: https://huggingface.co/SperoAI/odesa-1-pro

## Features

- voice_cloning: no
- asr: yes
- languages: English
- streaming: no (offline transcription; low single-clip latency)
- license: Apache-2.0
- parameters: 26.6B total / 3.8B active per token
- model_size: 49.7 GiB BF16 safetensors, about 26.3 GiB in online FP8
- aa_pub_wer: 3.221% average over Earnings22-AA and VoxPopuli-AA
- main_7_wer: 5.233% across 69,985 utterances
- latency: 127.1 ms p50 at concurrency 1 on RTX PRO 6000; 90–115 ms with FP8 and DFlash-15
- throughput: 592.8x RTFx batched on one H200, over 220x on one L40S
- decoding: lossless DFlash-15 speculative decoding with a tuned Triton MoE configuration
- evaluation: all 75,544 public English utterances / 165.35 h, official Open ASR Leaderboard normalizer, zero test leakage

## Comparison

- languages: English
- streaming: ❌
- license: Apache-2.0

## Innovation

The hard part here is evaluation discipline: the authors score every official public utterance rather than a subsample and publish the normalizer and zero-leakage claim alongside the WER. On the systems side, combining a sparsely active MoE with lossless speculative decoding turns a 26.6B model into a commercially permissive ASR option with sub-130 ms single-stream latency and roughly 600x batched throughput.
