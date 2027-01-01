# Weiheng Peng · RLD Research

Founder of **[RLD Technologies LLC](https://rldgo.com)** (Wyoming, US) — building **open-source generative video infrastructure (`RLD Research`)** and **enterprise AI workflow automation**.

- **Website:** [rldgo.com](https://rldgo.com) · [RLD Research](https://rldgo.com/#/research)
- **Hugging Face:** [huggingface.co/RLDResearch](https://huggingface.co/RLDResearch)
- **Contact:** `contact@rldgo.com`

---

## Featured Open-Source Releases (RLD Research)

| Repository | Focus | Verified Benchmarks (Single 96GB RTX PRO 6000 Blackwell) | Hugging Face |
| :--- | :--- | :--- | :--- |
| **[rld-magi2-turbo](https://github.com/sdpwh7-ux/rld-magi2-turbo)** (`v0.3.0`) | Single-GPU acceleration for 482B 2-bit QTIP MAGI-2 video diffusion | **2.51–2.69×** native 24fps zero-RIFE (`540p: 84.8–91.1s`, `720p: 207.2s`, peak `83.3 GiB`) · up to **3.95×** Turbo (`12.5fps + RIFE`, `720p: 138.0s`) | [RLDResearch/rld-magi2-turbo](https://huggingface.co/RLDResearch/rld-magi2-turbo) |
| **[rld-h3-turbo](https://github.com/sdpwh7-ux/rld-h3-turbo)** (`v0.2.0`) | Production Python & ComfyUI acceleration for MiniMax-H3 1.5 | **48/48** scenes (`480p: 6.54s`, `720p: 13.30s`, `1080p` via `480p + 2-step RefVSR: 39.85s`, A/V sync `≤ 0.67 ms`) · `PrefixStream` `58.29s` flat `42.5–42.6 GiB` GPU VRAM · `ClipBin` segment reshoot (`41.8s`, PSNR `37.5–38.4 dB`) | [RLDResearch/rld-h3-turbo](https://huggingface.co/RLDResearch/rld-h3-turbo) |
| **[rld-h3-singularity-voice-lora](https://github.com/sdpwh7-ux/rld-h3-singularity-voice-lora)** (`v0.1.0`) | Single-base rank-64 Post-PI-4 audio-visual voice-locking LoRA (`307.16 MiB`, trained on `192GB B200`) | Held-out 3-step `12–14s`: single-speaker `CAM++ 0.650`, cross-gender male `0.770`, dual-speaker alternating `S1 0.748 / S2 0.805` (`+0.363` separation margin) | [RLDResearch/rld-h3-singularity-voice-lora](https://huggingface.co/RLDResearch/rld-h3-singularity-voice-lora) |

---

## Current Research Focus

- **Few-step distillation for 482B MoE video diffusion** (scaling multi-resolution `480p–720p` anti-ghosting distillation on `192GB B200` / multi-GPU NVLink `H100`/`H200` clusters)
- **Training-free progressive-resolution sampling & open latent upscaling** for native 24fps video generation
- **Multi-speaker audio-visual voice locking & ultra-low-latency diffusion inference**
- **Automated video diffusion quality regression** (12-frame anti-ghosting, A/V sync, ASR & speaker-embedding checks)
