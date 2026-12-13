---
release_date: "December 4, 2026"
model_name: "Cohere Transcribe 2"
category: "asr"
summary: "Cohere — 2B open-weight ASR for 14 languages with automatic language detection, word-level timestamps and standalone forced alignment from one encoder pass, the most accurate open model on the Open ASR Leaderboard at release."
slug: "cohere-transcribe-2"
---

# Cohere Transcribe 2

Cohere Transcribe 2 is a 2B-parameter open-weight speech recognition model covering 14 languages, succeeding the March 2026 release. It adds word-level timestamps, automatic language detection, verbatim or clean transcript modes, and standalone forced alignment — all from a single FastConformer encoder pass. The encoder uses rotary position embeddings, QK normalization, SwiGLU and RMSNorm; a lightweight grouped-query-attention Transformer decoder generates tokens, and two small heads time the words at 80 ms resolution. At release it was the most accurate open model on the Open ASR Leaderboard, third overall behind two commercial APIs, and it led the Far-field ASR Leaderboard; a 450M Nano sibling outperforms the previous 2B release across all 14 languages. vLLM serves 4,310 RTFx on long audio on one H100. Native token-by-token streaming is not supported, though VAD-segmented streaming over WebSockets works. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/CohereLabs/cohere-transcribe-2.0
- Demo: https://huggingface.co/spaces/CohereLabs/cohere-transcribe-2.0
- Blog: https://cohere.com/blog/transcribe-2
- Paper: https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07
- Benchmark: https://huggingface.co/spaces/hf-audio/open_asr_leaderboard
- Predecessor: https://huggingface.co/CohereLabs/cohere-transcribe-03-2026

## Features

- voice_cloning: no
- asr: yes
- languages: 14 (Arabic, German, Greek, English, Spanish, French, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Vietnamese, Chinese)
- streaming: no (offline transcription; VAD-segmented WebSockets via vLLM)
- license: Apache-2.0
- parameters: 2B, with a 450M Nano sibling
- architecture: FastConformer encoder with RoPE, QK normalization, SwiGLU and RMSNorm; GQA Transformer decoder; two timestamp heads
- timestamps: word-level at 80 ms resolution; token-level timing for Chinese, Japanese and Korean
- transcript_modes: verbatim and clean
- language_detection: automatic, or set explicitly; auto matches explicit language on clips of 4 s or longer
- long_form: audio over 35 s split at quiet points and rejoined via `audio_chunk_index`
- throughput: 4,310 RTFx on long audio and 3,969 RTFx with 80 ms timestamps on one H100 through vLLM
- serving: vLLM layout repo `cohere-transcribe-2.0-vllm`; fast-gpu-asr with FP8 encoder GEMMs and CUDA graphs
- limitations: no native streaming and no unstructured prompting or custom vocabulary

## Comparison

- languages: 14
- streaming: ❌
- license: Apache-2.0

## Innovation

Producing the transcript, word timings and a standalone forced alignment in one encoder pass removes the usual second alignment model. The 80 ms timestamp heads, automatic language detection and explicit clean/verbatim modes make the same checkpoint useful for both captioning and alignment work, and the authors publish per-dataset FLEURS error rates plus a human preference study rather than a single leaderboard number.
