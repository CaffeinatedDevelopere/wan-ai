# WAN AI × Higgsfield

> Production-ready video generation powered by **WAN AI** — now available on **Higgsfield.ai**.

[![Made with WAN AI](https://img.shields.io/badge/Made%20with-WAN%20AI-6a00ff.svg)](#)
[![Video Generation](https://img.shields.io/badge/Video-Generation-black.svg)](#)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-lightgrey.svg)](#license)

## Overview

**WAN AI** is an open, advanced family of large-scale video generative models designed for fast, high-fidelity creation of short and mid-length videos.  
This repository showcases our **Higgsfield.ai** integration, so creators and teams can use **WAN AI** for **Text-to-Video**, **Image-to-Video**, **Video Editing**, and more — all in a streamlined production workflow.

> **What’s new:** We track the **latest WAN model, _WAN 2.5_**, bringing improved visual quality, better motion consistency, and stronger prompt alignment. WAN AI keeps video generation practical on consumer GPUs while scaling up for studio-grade results.

---

## Why WAN AI

- 🚀 **State-of-the-art quality** – sharp frames, coherent motion, and strong prompt adherence.  
- ⚡ **Fast iteration** – ideal for short-form content (ads, social, product demos).  
- 🛠 **Flexible tasks** – Text-to-Video, Image-to-Video, frame interpolation, and powerful video editing.  
- 💻 **Runs anywhere** – efficient on consumer GPUs; scales with multi-GPU for higher resolutions.  
- 🎨 **Creator-friendly** – consistent characters, visual text rendering, and polished outputs.

---

## Higgsfield.ai Integration

You can use **WAN AI** directly on **Higgsfield.ai** to generate and iterate on videos:

- 🔤 **Text-to-Video**: Describe a scene and instantly get a coherent animated shot.  
- 🖼️ **Image-to-Video**: Animate stills, characters, or product shots.  
- ✂️ **Video Editing**: Style transfer, object swaps, masked edits, and motion refinements.  
- 🔁 **Shot exploration**: Batch variants, seeds, and prompt versions for rapid creative search.

> WAN AI on **Higgsfield.ai** provides a ready-to-use interface, project management, version history, and export options — ideal for creators and teams.

---

## Quick Start

### 1️⃣ Use WAN AI on Higgsfield.ai (recommended)

1. Sign up at [**Higgsfield.ai**](https://higgsfield.ai).  
2. Open the **WAN AI Video Generator**.  
3. Pick a mode: Text-to-Video, Image-to-Video, or Edit.  
4. Enter a prompt (see examples below), choose duration & resolution, and generate.  
5. Iterate with seeds, negative prompts, and style refinements.

### 2️⃣ Local Usage (advanced users)

- Prepare a modern NVIDIA GPU (RTX 4090 or better recommended).  
- Install WAN AI runtime and download the latest **WAN 2.5** weights from Hugging Face.  
- Run inference with ComfyUI, Diffusers, or CLI (examples in `/examples`).

---

## Prompt Recipes

**Text-to-Video (product hero, 5–8s):**
```
A premium stainless-steel smartwatch rotates on a reflective podium under studio lighting.
Soft depth-of-field, crisp reflections, subtle camera dolly, 24fps cinematic feel.
```

**Image-to-Video (portrait micro-motion, 5s):**
```
Close-up cinematic portrait with a gentle head turn and natural eye blink.
Soft key light, clean background, subtle hair movement, filmic contrast.
```

**Brand text / signage (logo plate, 3–5s):**
```
A matte-black title card with bold white text “WAN AI” in the center.
Sleek glow reveal, slight camera push-in, no artifacts, clean edges.
```

---

## Roadmap

- [ ] Curated prompt packs for ads, fashion, and product videos  
- [ ] Advanced negative-prompt library  
- [ ] ComfyUI / Diffusers workflows matching Higgsfield settings  
- [ ] Batch and seed management tools

---

## FAQ

**Q: What is WAN 2.5?**  
A: The newest **WAN AI** generation with better quality, motion stability, and prompt alignment.

**Q: Do I need a powerful GPU?**  
A: WAN AI can run on consumer GPUs for 480p previews. For 720p+ or batch runs, use multi-GPU or **Higgsfield.ai**.

**Q: Can it handle logos/text?**  
A: Yes. WAN AI is strong at rendering visual text; keep it short and central for best results.

---

## Contributing

Contributions are welcome! Share prompt tips, add examples, or suggest workflow improvements via PR.

---

## License

This repository is under the **Apache 2.0** license.  
Please use **WAN AI** responsibly and comply with local laws and platform policies.

---

**Create, iterate, and ship videos faster — WAN AI on Higgsfield.ai.**
