---
release_date: "December 5, 2026"
model_name: "AmphionLive-1.0-0.6B"
category: "a2a"
summary: "AmphionTeam — smallest multilingual full-duplex voice interaction checkpoint, a 0.6B BF16 Thinker from Qwen3-0.6B that processes incoming audio in 80 ms frames while speaking, with tool calling and backend delegation."
slug: "amphionlive-0-6b"
---

# AmphionLive-1.0-0.6B

AmphionLive-1.0 is a multilingual full-duplex speech interaction model from the Amphion team. It processes incoming audio in 80 ms frames while it is speaking, so users can interrupt mid-reply; with the AmphionLive harness it can answer voice questions, call tools and delegate longer tasks to a backend agent. This 0.6B checkpoint is the smallest in the family, intended for scaling studies and ablations. It bundles a BF16 Thinker with the LoRA adapter merged into Qwen3-0.6B, plus the tokenizer, chat template, audio projector and duplex heads. The serving setup pairs it with a streamed ASR encoder from NVIDIA. The authors note that no verified full-server memory measurement exists yet for this checkpoint. AmphionLive's weight contributions are Apache-2.0, the Qwen3 backbone is Apache-2.0, and the MiMo-derived chat template keeps MIT terms.

## Links

- HuggingFace: https://huggingface.co/AmphionLive/AmphionLive-1.0-0.6B
- GitHub: https://github.com/AmphionTeam/AmphionLive
- Website: https://amphionlive.github.io/
- arXiv: https://arxiv.org/abs/2612.13684
- Dataset: https://huggingface.co/datasets/AmphionLive/EmiliaDuplex
- Collection: https://huggingface.co/AmphionLive

## Features

- text: yes (text side of the duplex agent and tool calls)
- video: no
- audio: yes (80 ms input frames while speaking)
- max_duration: not stated
- sample_rate: not stated
- license: Apache-2.0 (MiMo chat template MIT)
- parameters: 0.6B
- base_model: Qwen/Qwen3-0.6B with merged LoRA adapter
- duplex: full duplex with mid-reply barge-in
- frame_size: 80 ms
- capabilities: voice question answering, tool calling, delegation to a backend agent
- serving: AmphionLive harness with a streamed ASR encoder from nvidia/nemotron-3.5-asr-streaming-0.6b
- family: 1.7B, 4B, 9B and a shared talker are published separately
- caveat: no verified full-server memory measurement for this checkpoint

## Comparison

- text: ✅
- video: ❌
- audio: ✅
- max_duration: —
- sample_rate: —
- license: Apache-2.0

## Innovation

The 0.6B checkpoint exists to make full-duplex behavior measurable as a scaling variable: same architecture and duplex heads as the larger family, but a tiny merged LoRA Thinker on Qwen3-0.6B. Publishing the EmiliaDuplex training set alongside it lets the turn-taking behavior be studied rather than only demonstrated.
