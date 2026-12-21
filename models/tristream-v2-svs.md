---
release_date: "October 21, 2026"
model_name: "TriStream-V2-SVS"
category: "tts"
summary: "CorxLabs — gated zero-shot singing voice conversion model that re-voices a sung performance while keeping its pitch and lyrics, built on the TriStream architecture."
slug: "tristream-v2-svs"
---

# TriStream-V2-SVS

TriStream-V2-SVS is CorxLabs' zero-shot singing voice conversion model, a fine-tune of TriStream-SVS-300M. It re-voices a sung performance in a target singer's timbre while keeping the original pitch and lyrics. The repository is gated, so these details come from its Hub metadata and the public base model card. Weights are CC BY-NC-SA 4.0.

## Links

- HuggingFace: https://huggingface.co/CorxLabs/Tristream-V2-SVS
- Website: https://www.corx-labs.com/
- Predecessor: https://huggingface.co/CorxLabs/TriStream-SVS-300M

## Features

- parameters: 765M run checkpoint
- voice_cloning: yes (zero-shot singing voice conversion)
- asr: no
- languages: not stated
- streaming: no
- license: CC BY-NC-SA 4.0
- task: singing voice conversion (SVC)
- architecture: TriStream three-stream source/filter/residual design with lyric encoder and late fusion trunk
- base_model: CorxLabs/TriStream-SVS-300M
- access: gated repository
- checkpoints: best, contender, voice and latest under `checkpoints/runs/ts-765m`
- runtime: PyTorch

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: —
- streaming: ❌
- license: CC BY-NC-SA 4.0

## Innovation

TriStream separates pitch, timbre and texture into three encoder streams that only meet late in the network, so singer identity is confined to the filter stream.
