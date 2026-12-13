---
release_date: "June 22, 2026"
model_name: "BlueMagpie-TTS"
category: "tts"
summary: "OpenFormosa — Mandarin and Mandarin/English code-switching TTS with a two-mode recovery release: fixed speaker-centroid conditioning and speaker-reference-audio-only conditioning, Apache-2.0 files with research-only bundled speaker vectors."
slug: "bluemagpie-tts"
---

# BlueMagpie-TTS

BlueMagpie-TTS V1 is an open Mandarin and mixed Mandarin/English text-to-speech checkpoint from OpenFormosa. This Hub repository is the selected "two-mode recovery" release: files that regressed the production speaker-reference path on experimental branches were not promoted. The two supported modes are centroid-only conditioning and speaker-reference-audio-only conditioning, with reference audio window-averaged into a speaker embedding. Generation uses 10 inference timesteps and a punctuation-aware stop schedule that lowers the threshold from 0.50 after 75% of the estimated duration and accepts one stop hit; output is capped at the native-rate estimate plus one latent step. The hosted Space keeps Speaker A as default and loads a 192-dimensional L2-normalized Speaker B embedding from `checkpoints/speaker_b_embedding.pt`. Model files, code and config are Apache-2.0, but the bundled speaker vectors are research-use only and are excluded from that license.

## Links

- HuggingFace: https://huggingface.co/OpenFormosa/BlueMagpie-TTS
- Demo: https://huggingface.co/spaces/OpenFormosa/BlueMagpie-TTS

## Features

- voice_cloning: yes (speaker centroid or 3 s reference-audio embedding)
- asr: no (no ASR, speaker verification or candidate reranking in the request path)
- languages: Mandarin, English code-switching
- streaming: no
- license: Apache-2.0 (model files; bundled speaker vectors research use only)
- conditioning_modes: centroid-only, speaker-reference-audio-only
- inference_timesteps: 10
- speaker_embedding: 192-dim L2-normalized; 3 s window with 1.5 s hop from reference audio
- stop_schedule: 0.50 threshold, lowered after 75% of estimated duration to 0.05 at 95%, one stop hit accepted
- hosted_profile: Speaker A default; Speaker B embedding with `generation_seed=56789` and `speaker_projector_scale=1.125`
- limitations: speaker-centroid modes are research paths; use only own or consented reference audio

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: Mandarin, English
- streaming: ❌
- license: Apache-2.0

## Innovation

The release is unusually explicit about what was excluded: private speaker registries, training-data metadata and experimental branches that regressed the production reference path are not shipped, leaving only the two conditioning modes that were verified. Separating Apache-2.0 model files from research-only bundled speaker vectors also makes the consent boundary clear for a code-switching voice-cloning system.
