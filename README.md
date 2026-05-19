# LoRA Training Guide

A practical guide and workspace for training custom LoRAs with ComfyUI and Flux Dev. Covers the full pipeline from raw images to a working `.safetensors` file.

Pair this with the [comfyui-workflows](https://github.com/CastilloworksAi/comfyui-workflows) repo which has all the workflow JSON files referenced in this guide.

---

## What's in here

- [`GUIDE.md`](GUIDE.md) — full beginner walkthrough: image generation basics, every workflow explained, and the complete 0-to-trained-LoRA pipeline
- `datasets/my_subject/` — put your training images and caption `.txt` files here
- `output/` — trained LoRA files land here after training completes

---

## Quick start

1. Clone this repo somewhere convenient:
```bash
git clone https://github.com/CastilloworksAi/lora-training-guide
```

2. Put your training images in `datasets/my_subject/`

3. Caption them using `caption_batch.json` or `caption_single.json` from the workflows repo

4. Open `flux_lora_train.json` in ComfyUI and point the dataset path to `./datasets/my_subject`

5. Run training — your LoRA saves to `./output/`

6. Move the `.safetensors` to `~/ComfyUI/models/loras/flux/` and use it in generation workflows

Full details in [`GUIDE.md`](GUIDE.md).

---

## Dataset checklist

Before training:
- [ ] 20–50 images of your subject in the `datasets/my_subject/` folder
- [ ] Varied: different angles, lighting, expressions, backgrounds
- [ ] Each image has a matching `.txt` caption file with the same filename
- [ ] Every caption includes your trigger word (`ohwx`, `TOK`, or whatever you chose)
- [ ] No group shots, no heavy filters

---

## Training settings (tuned for Flux, 16GB VRAM)

These are the defaults in `flux_lora_train.json` and work well as a starting point:

| Setting | Value | Notes |
|---|---|---|
| Steps | 3000 (4 loops × 750) | Good for 20–50 images |
| Rank | 16 | Balanced quality vs file size |
| Optimizer | CAME | Adaptive — no manual LR tuning needed |
| Resolution | 512 / 768 / 1024 multi-res | Flux performs well with multi-resolution |
| Gradient checkpointing | On | Reduces VRAM usage |
| Cache latents | Disk | Reduces VRAM usage |

If you get out-of-memory errors: reduce batch size to 1, or remove the 1024 resolution `TrainDatasetAdd` node.

---

MIT License — castilloworks.ai
