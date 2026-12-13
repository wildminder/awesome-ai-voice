---
release_date: "November 7, 2026"
model_name: "Sophon-Realtime 32B Flash"
category: "a2a"
summary: "Adventists AI — throughput-focused 32B full-duplex voice build that serves up to 40 concurrent users per 80 GB GPU with about 0.22 s to first audio, sharing the family's strongest open full-duplex brain."
slug: "sophon-realtime-32b-flash"
---

# Sophon-Realtime 32B Flash

Sophon-Realtime 32B Flash is the high-throughput build of the Sophon-Realtime v1 family. All three builds share the same 32B thinker — the strongest open full-duplex brain in the authors' comparison, with VoiceBench 82.8 and Big Bench Audio 81.8% — but Flash changes how the reply becomes sound, trading some paralinguistic expressiveness for users per GPU. It reaches first audio in about 0.22 s and supports up to 40 concurrent streams on one 80 GB GPU (0.58–0.67 s at 40 users in the 1.6.3 measurement). It accepts 3–10 s zero-shot voice cloning, speaks Chinese, English and Japanese, writes sound tags, supports spoken tool calling via an OpenAI GPT-Live-compatible gateway, and can LoRA-fine-tune the thinker while leaving hearing, voice and turn-taking untouched. Weights and code are Apache-2.0; a BF16 thinker variant is published separately.

## Links

- HuggingFace: https://huggingface.co/adventists-ai/Sophon-Realtime-32B-Flash
- GitHub: https://github.com/adventists-ai/sophon-realtime
- Demo: https://huggingface.co/spaces/adventists-ai/Sophon-Realtime
- Website: https://www.adventists.ai/
- Predecessor: https://huggingface.co/adventists-ai/Sophon-Realtime-v1
- Collection: https://huggingface.co/collections/adventists-ai/sophon-realtime-6afb357253a3a8905ad758b0

## Features

- parameters: 32B thinker with FP8 quantization; BF16 variant published separately
- text: yes (streaming transcript with tags)
- video: yes (camera input in the family demo)
- audio: yes (24 kHz base64 WAV chunks out)
- max_duration: not stated
- sample_rate: 24 kHz output
- license: Apache-2.0
- duplex: full duplex with early drafting, barge-in and back-channels
- first_audio: 0.22 s at one stream; 0.58 / 0.67 s at 40 streams
- concurrency: up to 40 users per 80 GB GPU
- languages: Chinese, English, Japanese
- voice_cloning: yes (3–10 s reference clip, from 1.1.0)
- architecture: one vLLM-Omni model with thinker, talker and voices; flash plugin and start scripts bundled
- tool_calling: Full-Duplex-Bench v3 Pass@1 48% with 100% response rate
- voicebench: 82.8; big_bench_audio: 81.8% (shared 32B brain)
- hardware: one 80 GB GPU; ~64 GB for the separate BF16 build
- version: v1.2.0 dated November 13, 2026; measured November 29 with code 1.6.3
- deployment: `/v1/chat/completions` and `/v1/realtime`; optional live gateway for GPT-Live clients

## Comparison

- text: ✅
- video: ✅
- audio: ✅
- max_duration: —
- sample_rate: 24 kHz
- license: Apache-2.0

## Innovation

Flash isolates the serving trade-off inside a shared-brain family: the thinker, hearing and turn-taking are identical to Tag, but the sound path is optimized so a single 80 GB GPU can host 40 simultaneous conversations with about 0.22 s to first audio. The authors publish the concurrency curve rather than only the single-stream number, and keep the same APIs across Tag and Flash so a deployment can switch builds without changing clients. That makes the release a practical high-density option for call-centre and in-car assistants rather than a separate model claiming new quality.
