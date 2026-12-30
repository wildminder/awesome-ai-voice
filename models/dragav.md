---
release_date: "December 21, 2026"
model_name: "DragAV"
category: "a2a"
summary: "SJTU — motion-controllable joint audio-video generation that turns a first frame, caption and point trajectories into a video with synchronized stereo sound."
slug: "dragav"
---

# DragAV

DragAV generates a moving scene and its stereo soundtrack together from a first frame, a caption and a set of point trajectories. Trajectories reach the video through motion memory tokens and the audio through kinematics tokens at 40 Hz, so impacts line up with motion without any reference audio. It is a LoRA adapter on the FL2VA partition of MiniMax-H3, trained on the DragAV-500K dataset. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/guangzhaoli/DragAV
- GitHub: https://github.com/guangzhaoli/DragAV
- arXiv: https://arxiv.org/abs/2612.34078
- Demo: https://drag-av.github.io/
- Dataset: https://huggingface.co/datasets/guangzhaoli/DragAV-500K

## Features

- parameters: LoRA adapter on MiniMax-H3 FL2VA (rank 128)
- text: yes (caption)
- video: yes (first frame plus point trajectories)
- audio: no (no reference audio required)
- max_duration: not stated
- sample_rate: not stated
- license: Apache-2.0
- base_model: MiniMaxAI/MiniMax-H3 (FL2VA)
- motion_input: dense point trajectories
- output: video plus stereo audio
- dataset: DragAV-500K (500K clips with captions and trajectories)
- benchmark: DragAV-Bench (1,000 clips, 200 sounding-object categories)
- metrics: trajectory error 7.65 px EPE, audio-motion contact 0.406, event timing error 101 ms

## Comparison

- text: ✅
- video: ✅
- audio: ❌
- max_duration: —
- sample_rate: —
- license: Apache-2.0

## Innovation

DragAV gives each modality motion signals aligned to its own tokens — motion memory for video and 40 Hz kinematics tokens for audio — instead of conditioning only the video tokens, so sound timing follows the trajectories.
