---
release_date: "December 30, 2026"
model_name: "Lansy-ASR-Arabic-v1"
category: "asr"
summary: "Lansy — 0.76B Arabic and English ASR for dialects and code-switching, with streaming and word timestamps, runs on CPU."
slug: "lansy-asr-arabic-v1"
---

# Lansy-ASR-Arabic-v1

Lansy-ASR-Arabic-v1 transcribes Arabic dialects and English words inside Arabic speech. It is a 0.76B Zapformer transducer built on GigaAM-Multilingual-v2. The same weights work offline and in streaming mode. Weights are for non-commercial research and evaluation; the inference code is Apache-2.0. The Hugging Face page is gated, access is granted automatically.

## Links

- HuggingFace: https://huggingface.co/collabo-tech/Lansy-ASR-Arabic-v1
- Website: https://lansy.ai/arabic-asr
- Benchmark: https://github.com/Natural-Language-Processing-Elm/open_universal_arabic_asr_leaderboard
- Predecessor: https://huggingface.co/ai-sage/GigaAM-Multilingual-v2

## Features

- voice_cloning: no
- asr: yes
- languages: Arabic, English
- streaming: yes (160, 320 or 640 ms chunks)
- license: Research Only (Lansy-ASR Research License 1.0; code Apache-2.0)
- parameters: 0.76B
- architecture: Zapformer encoder, RNN-T decoder
- timestamps: word-level
- wer: 19.81% average on the six Open Universal Arabic ASR Leaderboard test sets (authors' run)
- cpu_speed: 5.2 min per hour of audio on 8 threads of an i7-11700K
- limitations: no punctuation, no speaker labels

## Comparison

- languages: Arabic, English
- streaming: ✅
- license: Research Only

## Innovation

One set of weights covers offline and streaming recognition of Arabic dialects mixed with English. Streaming costs accuracy: on a 400-clip subset per test set, average WER is 20.02% offline and 22.92% with 640 ms chunks.
