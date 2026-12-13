---
release_date: "November 7, 2026"
model_name: "Sophon-Realtime v1"
category: "a2a"
summary: "Adventists AI — open 32B full-duplex voice agent family that listens and speaks simultaneously, drafts replies during user speech, hears paralinguistic cues and performs them as sound tags, with Apache-2.0 code and weights."
slug: "sophon-realtime-v1"
---

# Sophon-Realtime v1

Sophon-Realtime v1 is an open full-duplex voice model family from Adventists AI. The family shares one 32B "brain" — a thinker that listens continuously, decides turn-taking in a single token, and writes a tagged text reply — while three builds differ only in how that reply becomes sound: Tag (paralinguistic voice), Flash (throughput; up to 40 concurrent users per 80 GB GPU) and E2E (continuous speech vectors, ~0.25 s first audio). This repository holds the recommended 32B-Tag weights, byte-identical to `Sophon-Realtime-32B-Tag`. The model hears how something is said — hesitation, sarcasm, laughter, sighs — and performs it in its own voice rather than reading the tag aloud. It supports barge-in, back-channels, spoken tool calling through an OpenAI GPT-Live-compatible gateway, zero-shot voice cloning from a 3–10 s clip, and LoRA fine-tuning of the thinker. Code and weights are Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/adventists-ai/Sophon-Realtime-v1
- GitHub: https://github.com/adventists-ai/sophon-realtime
- Demo: https://huggingface.co/spaces/adventists-ai/Sophon-Realtime
- Blog: https://www.adventists.ai/research/
- Collection: https://huggingface.co/collections/adventists-ai/sophon-realtime-6afb357253a3a8905ad758b0
- Paper: https://arxiv.org/abs/2609.21967

## Features

- parameters: 32B thinker; E2E talker about 350M
- text: yes (streaming transcript alongside audio, with sound tags)
- video: yes (camera input in the hosted demo)
- audio: yes (continuous microphone input, 24 kHz audio chunks out)
- max_duration: not stated
- sample_rate: 24 kHz output
- license: Apache-2.0
- duplex: full duplex — listens while speaking, drafts during pauses, drops drafts on interruption
- turn_taking: single-token decision for finished / still talking / back-channel / thinking
- architecture: DuplexJev 32B speech-decision thinker + talker + voices, served as one vLLM-Omni model
- variants: Tag (this repo), Flash, E2E; 4B-Flash for smaller GPUs
- voice_cloning: yes (3–10 s reference clip, from 1.1.0; own voice or with permission only)
- tool_calling: Full-Duplex-Bench v3 Pass@1 48% with 100% response rate; OpenAI GPT-Live-compatible live mode
- voicebench: 82.8 (level with GPT-4o-mini-Audio; #1 among open full-duplex models)
- big_bench_audio: 81.8%
- paralinguistic_understanding: 48.6 on LISTEN / StressTest / MSPB, #1 overall
- nvvs_superbench: 0.86 Chinese / 0.80 English with the Tag build
- first_audio: about 0.22 s with Flash, 0.25 s with E2E
- concurrency: up to 16 users per GPU for Tag and E2E, 40 for Flash
- hardware: one 80 GB GPU per build; one command via vLLM-Omni
- fine_tuning: LoRA on the thinker with ms-swift; audio encoder and turn-taking stay frozen
- version: v1.2.0 dated November 13, 2026 (repository created November 7)

## Comparison

- text: ✅
- video: ✅
- audio: ✅
- max_duration: —
- sample_rate: 24 kHz
- license: Apache-2.0

## Innovation

The brain keeps listening while it talks and writes a reply from the first pause; if the user cuts in, the draft is discarded before it is heard. Turn-taking is a single token from the same model that writes the reply, so there is no separate VAD/endpointing stage to tune. The other distinctive piece is paralinguistics: the thinker is rated #1 on tone understanding and emits sound tags that the voice stage performs as laughter, sighs or throat-clearing. Publishing code and 32B weights under Apache-2.0, with a GPT-Live-compatible gateway and LoRA fine-tuning that leaves turn-taking untouched, makes the design usable rather than just demoable.
