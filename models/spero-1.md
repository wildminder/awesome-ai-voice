---
release_date: "December 3, 2026"
model_name: "Spero-1"
category: "tts"
summary: "PatientDesk AI / Spero Voice Lab — Apache-2.0 English TTS ranked #1 on Design Arena, shipping FP32 LoRA adapters and a full Triton serving stack with six-stream sampling, defect gating and about 152 ms streaming TTFA."
slug: "spero-1"
---

# Spero-1

Spero-1 is an open-weight English TTS release from PatientDesk AI / Spero Voice Lab, ranked #1 on Design Arena. The repository contains post-trained weights — about 462 MB of FP32 LoRA safetensors plus 2048-dimensional speaker tags — and the complete `spero_tts` inference stack: lossless BF16 Triton single-graph decoding, heterogeneous six-stream sampling, batched parallel D-sel defect gating with Whisper large-v3 and wav2vec2, zero-MOS physical prosody reranking, and about 150 ms causal streaming. It is built on Qwen3-TTS-12Hz-1.7B-Base at 12.5 Hz / 24 kHz, with a GRPO-trained male adapter (`spero-m1`) and a female voice (`spero-f1`), and supports zero-VRAM voice switching by pre-merging base, anchor and voice deltas into cached BF16 tensors. Post-training on 112 held-out prompts gives 2.18% WER and zero hard defects on the 24-prompt quality gate. Weights and inference code are Apache-2.0; training data and code are not released.

## Links

- HuggingFace: https://huggingface.co/cloud0day3/spero-1
- GitHub: https://github.com/0daycloud/spero-1
- Website: https://spero.audio
- Paper: https://huggingface.co/papers/2612.08475
- Predecessor: https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base

## Features

- voice_cloning: no (two named voices via adapters and speaker tags)
- asr: no
- languages: English
- streaming: yes (152–157 ms TTFA)
- license: Apache-2.0 (weights and inference code; training data/code not released)
- base_model: Qwen/Qwen3-TTS-12Hz-1.7B-Base at 12.5 Hz and 24 kHz
- parameters: 462 MB FP32 LoRA adapters plus 16.7 KB of 2048-d speaker tags
- architecture: six-stream BF16 Triton single-graph decoding, in-batch text normalization, D-sel defect gating, zero-MOS prosody reranking
- voices: spero-f1 and spero-m1 (rank-32 GRPO male adapter)
- speed: 2.85–3.74x real time for full six-take decoding; 152 ms streaming TTFA; 21 s cold load
- quality_gate: 0/24 hard defects, 2.18% WER, 0.9346 prosody, 2.42x faster with reranking
- hardware: 24 GB+ VRAM for the default quality mode
- sample_rates: 24 kHz native, plus 16 kHz / 8 kHz PCM16 and G.711 mu-law for telephony
- voice_switching: zero-VRAM in-place BF16 tensor copy to fixed GPU addresses

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: English
- streaming: ✅
- license: Apache-2.0

## Innovation

Spero-1 treats synthesis as a selection problem: generate six takes, gate them in parallel with Whisper and wav2vec2 detectors, rerank with a physical-prosody score, and serve the whole pipeline as one Triton graph. The zero-VRAM voice switch is a practical serving trick — merged tensors are cached in CPU RAM and copied into fixed GPU addresses so CUDA graphs do not break when changing voices.
