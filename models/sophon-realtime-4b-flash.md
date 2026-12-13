---
release_date: "November 16, 2026"
model_name: "Sophon-Realtime 4B Flash"
category: "a2a"
summary: "Adventists AI — 4B single-24 GB-GPU full-duplex voice agent with barge-in, back-channels and sound tags, roughly three times the accuracy of Haru-4B and ahead of both 7B open full-duplex models tested."
slug: "sophon-realtime-4b-flash"
---

# Sophon-Realtime 4B Flash

Sophon-Realtime 4B Flash is the small build of Adventists AI's full-duplex voice family. It listens while you talk, waits through pauses, answers in about 0.2 s and stops as soon as you cut in; it also back-channels and produces sound tags. The 4B brain is `DuplexJev-4B-Para` with a tag-writing adapter merged in, and this Flash build runs on one 24 GB GPU or a 16 GB Mac. The authors are explicit about the trade-off: conversation skills and Full-Duplex-Bench scores stay close to the 32B builds, but world knowledge drops sharply (VoiceBench 62.4 vs 82.8; Big Bench Audio 44.3% vs 81.8%) and there is no tool calling or vision. It is positioned for local demos, companions, characters and turn-taking research, with the 32B builds or hosted API for answers that must be right. Code and weights are Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/adventists-ai/Sophon-Realtime-4B-Flash
- GitHub: https://github.com/adventists-ai/sophon-realtime
- Demo: https://huggingface.co/spaces/adventists-ai/Sophon-Realtime?mode=rt4b
- Website: https://www.adventists.ai/
- Predecessor: https://huggingface.co/adventists-ai/Sophon-Realtime-v1
- Dataset: https://huggingface.co/datasets/adventists-ai/sophon-realtime-4b-compare

## Features

- parameters: 4B thinker in BF16
- text: yes (streaming transcript with sound tags)
- video: no (speech only)
- audio: yes (continuous input; OpenAI Realtime-compatible WebSocket)
- max_duration: not stated
- sample_rate: 24 kHz output
- license: Apache-2.0
- duplex: full duplex with barge-in, back-channels and pause handling
- first_audio: about 0.2 s
- hardware: one 24 GB GPU, or a 16 GB Mac
- architecture: DuplexJev-4B-Para brain with merged tag-writing adapter, talker and voices
- voice_cloning: yes (3–10 s reference clip; own voice or with permission only)
- voicebench: 62.4 (32B family: 82.8)
- big_bench_audio: 44.3% (32B family: 81.8%)
- comparison: ahead of Haru-4B, PersonaPlex-7B and Moshi on VoiceBench, Big Bench Audio and Full-Duplex-Bench in the authors' same-pipeline test
- limitations: no tool calling, no vision, materially less knowledge than the 32B builds
- versions: weights 1.4.0, code 1.6.3
- deployment: vLLM-Omni one-command start script; OpenAI `/v1/realtime` protocol

## Comparison

- text: ✅
- video: ❌
- audio: ✅
- max_duration: —
- sample_rate: 24 kHz
- license: Apache-2.0

## Innovation

The interesting result is not a new architecture but an honest scaling study: the same full-duplex design that needs an 80 GB GPU at 32B is compressed to a 4B brain that fits one 24 GB GPU or a 16 GB Mac while retaining turn-taking, barge-in, back-channels and paralinguistic tags. The authors publish the exact questions, judge and pipeline for all four compared systems, and state where the small model is not competitive — no tools, no vision, and substantially weaker knowledge — so the checkpoint is clearly scoped to local interaction and research rather than general voice assistance.
