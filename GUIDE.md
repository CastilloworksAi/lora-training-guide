# Complete Beginner Guide — Image Generation & LoRA Training with ComfyUI

A practical walkthrough of the full pipeline: from generating your first image to training a custom LoRA. Written for people who are new to all of this.

---

## Table of Contents

- [Part 1 — What is all of this?](#part-1--what-is-all-of-this)
- [Part 2 — How to open everything](#part-2--how-to-open-everything)
- [Part 3 — ComfyUI basics](#part-3--comfyui-basics)
- [Part 4 — Workflows, one by one](#part-4--workflows-one-by-one)
- [Part 5 — Full 0-to-trained-LoRA pipeline](#part-5--full-0-to-trained-lora-pipeline)
- [Part 6 — Using your LoRA after training](#part-6--using-your-lora-after-training)
- [Part 7 — Open WebUI (local AI chat)](#part-7--open-webui-local-ai-chat)
- [Part 8 — Quick reference](#part-8--quick-reference)

---

## Part 1 — What is all of this?

Think of your setup like a photo studio, darkroom, and printing lab — all running locally on your machine.

**ComfyUI**
Your visual AI workbench. It lives at `http://localhost:8188`. You control it by connecting nodes together like a flowchart — each node does one job (load model, write prompt, generate image, save file). You don't need to write code.

**Models** (the large files in `ComfyUI/models/`)
These are the AI brains trained on billions of images. Think of different models as different artists with different strengths:
- **Flux Dev** — highly detailed, photorealistic, follows prompts closely
- **JuggernautXL** — versatile SDXL model, great all-rounder
- **Realistic Vision** — SD1.5, fast and reliable for faces and photos

**LoRA** (Low-Rank Adaptation)
A small add-on file (50–300MB) you train on top of a base model. The base model knows what "a person" looks like in general. A LoRA teaches it what a *specific* person, art style, or object looks like. You activate it with a trigger word like `ohwx` or `TOK`.

**Ollama + Open WebUI**
Your local AI chat. Lives at `http://localhost:3000`. Like ChatGPT but running entirely on your own hardware.

---

## Part 2 — How to open everything

**ComfyUI (image generation)**

Open your browser and go to: `http://localhost:8188`

If it's not running, open a terminal and start it:
```bash
cd ~/ComfyUI
python main.py
```
Wait 10–15 seconds for it to load, then open the browser.

**Open WebUI (AI chat)**

`http://localhost:3000`

---

## Part 3 — ComfyUI basics

**The canvas**
When you open ComfyUI you see a dark canvas with boxes connected by lines. Each box is a node. Each node does one job. Lines pass data left to right between nodes. You only need to find and edit the nodes with settings you want to change.

**Loading a workflow**
Top-right menu → Workflows, or press `Ctrl+O`. Your saved workflows appear in the panel on the right.

**Editing a node**
Click any node to select it. You'll see text fields, dropdowns, and sliders. Click and type to change values.

The nodes you'll edit most often:
- **Prompt nodes** — text boxes where you write what you want
- **Checkpoint/Model loader** — which model to use
- **LoRA loader** — which LoRA to use
- **EmptyLatentImage** — output size (width × height)

**Generating an image**
Load a workflow, type your prompt, press `Queue` or `Ctrl+Enter`. The image appears in the preview node and saves automatically to `ComfyUI/output/`.

**Seeds**
The seed controls randomness. Same seed + same prompt = same image. Set it to `-1` for a random result every time, or lock a number to reproduce something you liked.

**Red lines on the canvas**
A model file is missing. Click the dropdown on that loader node and select a model file you actually have. If the dropdown is empty, the file doesn't exist in your models folder yet.

---

## Part 4 — Workflows, one by one

### A. `SDXL_Default.json` — Starter / scratch pad

Basic image generation using JuggernautXL. Good for landscapes, objects, scenes, and general art.

**How to use:**
1. Load the workflow
2. Find the two `CLIPTextEncode` nodes — top is positive (what you want), bottom is negative (what you don't want)
3. Type your prompt in the positive box. Example: `a red sports car on a mountain road at sunset, cinematic`
4. Press Queue

**Settings to adjust:**
- Image size: find `EmptyLatentImage` → change width/height (SDXL works best at 1024×1024, 1024×768, or 768×1024)
- Steps: 20–30 is good for SDXL. More steps = more detail but slower
- CFG Scale: how closely it follows your prompt. 7 is default. Higher = more literal

---

### B. `X1.json` — SDXL with built-in prompting notes

Same as SDXL_Default but with yellow sticky notes on the canvas explaining how prompting works. Good for learning. Uses JuggernautXL.

---

### C. `ThinkDiffusion_LoRA.json` — SDXL + LoRA

SDXL generation with a LoRA slot. Use this to test and apply any SDXL-trained LoRA.

**How to use:**
1. Load the workflow
2. Find the `LoraLoader` node — it shows `your_lora_here.safetensors`
3. Click the dropdown and select your LoRA file
4. Include your trigger word in the positive prompt: `portrait of ohwx woman, professional headshot`
5. Adjust `lora_strength`:
   - `0.5–0.7` = blends naturally
   - `0.8–1.0` = strong likeness
   - Above `1.0` = usually too strong, artifacts appear

Note: Flux-trained LoRAs do NOT work in SDXL workflows and vice versa.

---

### D. `flux_creative_v1.json` — Flux creative generation

High-quality generation using Flux Dev. No LoRAs — pure base model. Best for creative, detailed, or photorealistic images.

**How to use:**
1. Load the workflow
2. Find `CLIPTextEncodeFlux` — it has two text boxes:
   - Top small box = short style/concept summary
   - Bottom big box = full detailed description
3. Press Queue

**Flux tips:**
- Write natural language sentences, not tag lists
- Flux ignores negative prompts the way SDXL uses them
- Good sizes: 1024×1024, 896×1152, 1152×896

Example:
```
# Good Flux prompt
"An orange tabby cat sitting on a sun-warmed windowsill, golden afternoon light
 streaming in, dust particles in the air, shallow depth of field, photorealistic"
```

---

### E. `flux_portrait_v1.json` — Flux portraits with detail boost

Same as flux_creative_v1 but with two LoRAs pre-loaded: `add_details` (sharpens faces and fine detail) and `AntiBlur` (reduces softness). Best workflow for portraits.

The seed defaults to fixed — change the number or switch to randomize to get different results.

---

### F. `image_z_image_turbo.json` — Fast generation

Uses z-image-turbo with a Qwen language model as the text encoder. Designed for speed — generates much faster than Flux. Less detailed, but great for quick prototyping and iteration.

---

### G. `face_dataset_builder.json` — Build a face training dataset

Step 1 of making a LoRA for a specific person. Give it one reference photo, and it generates 30–50 synthetic variations in different lighting, poses, and settings. Use this when you only have a few real photos.

**How to use:**
1. Load the workflow
2. Find the `LoadImage` node — load your reference photo (clear face, good lighting, front-facing or slight angle)
3. Queue it several times with different seeds to build up variety
4. Generated images save to `ComfyUI/output/`
5. Move them to your dataset folder: `./datasets/my_subject/`

---

### H. `caption_single.json` — Caption one image

Takes one image and creates a `.txt` caption file for it. Uses WD14 Tagger (auto-detects tags) and a vision LLM (writes a natural language description). Caption files are required for LoRA training.

**How to use:**
1. Load the workflow
2. Find `LoadImage` and load your image
3. Queue it
4. The `.txt` file saves to `./output/captions/`
5. Open the file and add your trigger word: `portrait of ohwx woman, long hair, smiling, outdoor`
6. Move the image and its `.txt` file to your dataset folder

---

### I. `caption_batch.json` — Caption a whole folder

Same as caption_single but processes every image in a folder automatically.

**How to use:**
1. Load the workflow
2. Find `Load Image Batch` — change the folder path to your dataset folder
3. Queue it — processes all images one by one
4. After it finishes, add your trigger word to every caption:
```bash
cd ./datasets/my_subject
sed -i 's/^/portrait of ohwx, /' *.txt
```
Replace `ohwx` with your actual trigger word.

---

### J. `flux_lora_train.json` — Train your LoRA

The training workflow. Reads your dataset (images + captions), runs them through Flux Dev thousands of times, and outputs a `.safetensors` LoRA file. Full walkthrough in Part 5.

---

## Part 5 — Full 0-to-trained-LoRA pipeline

### Step 1 — Collect your images

Gather 20–50 photos of the person, style, or object you want to train.

For a **person LoRA**:
- Different outfits, locations, and lighting
- Mix of close-up face, medium shot, and full body
- No group shots (the model will get confused about which person is the subject)
- No heavy filters or stylized edits
- `.jpg` or `.png` format

If you only have a few photos → use `face_dataset_builder` (workflow G) to generate synthetic variations first.

Put all images in: `./datasets/my_subject/`

---

### Step 2 — Caption your images

Every image needs a `.txt` caption describing what's in it. The caption must include your trigger word.

**Choose your trigger word** — something unique that won't appear in normal prompts:
- Good: `ohwx`, `TOK`, `sks`, `xyz123`
- Bad: `woman`, `man`, `person` (too generic — the model already knows these)

**Caption the images:**
- Under 10 images → use `caption_single` (workflow H) one by one
- 10+ images → use `caption_batch` (workflow I) on the whole folder

After captioning, every image should have a matching `.txt` file:
```
photo001.jpg  →  photo001.txt  ("portrait of ohwx, brown hair, smiling...")
photo002.jpg  →  photo002.txt  ("ohwx standing outdoors, casual outfit...")
```

---

### Step 3 — Configure the training workflow

Open ComfyUI → load `flux_lora_train.json`.

Find these nodes and change the following:

**`InitFluxLoRATraining`**
- `lora_file_name` → change to your subject name, e.g. `my_subject_v1`
- `output_path` → `./output/`

**`TrainDatasetAdd`** (there are 3 of these — change all of them)
- `dataset_path` → `./datasets/my_subject`
- `trigger_word` → your trigger word, e.g. `ohwx`

**`StringConstantMultiline`** (validation prompts)
- Change to prompts using your trigger word:
  `portrait of ohwx | ohwx smiling outdoors | closeup of ohwx face`

---

### Step 4 — Run the training

1. Press Queue (`Ctrl+Enter`)
2. Training begins. You'll see:
   - A loss graph updating over time
   - Validation images appearing every ~750 steps showing what the LoRA currently looks like
3. Do NOT close the browser tab while training
4. When complete, your LoRA saves to `./output/`

**Reading the loss graph:**
- Should steadily drop from ~0.1 toward ~0.01–0.05
- Flat or not dropping → captions are wrong or dataset quality is low
- Crashes to near-zero → overfit — too many steps
- Slightly bumpy is normal. Very spiky = learning rate too high

**Training time estimates** (varies by GPU):
- 1500 steps, 20 images: ~25–60 min on a 16GB GPU
- 3000 steps, 30 images: ~50–100 min on a 16GB GPU

---

### Step 5 — Move your LoRA to ComfyUI

After training, copy the LoRA to ComfyUI's LoRA folder so generation workflows can find it:

```bash
cp ./output/my_subject_v1.safetensors ~/ComfyUI/models/loras/flux/
```

---

## Part 6 — Using your LoRA after training

Once your `.safetensors` file is in `ComfyUI/models/loras/flux/`:

**For Flux workflows** (`flux_portrait_v1` or `flux_creative_v1`):
1. Open `flux_portrait_v1`
2. Find a `LoraLoader` node
3. Select your LoRA from the dropdown (`flux/my_subject_v1`)
4. Set `lora_strength` to `0.7` (adjust after seeing results)
5. Include your trigger word in the prompt: `portrait of ohwx...`
6. Queue it

**LoRA strength guide:**
- `0.4–0.6` = subtle, blends with model creativity
- `0.7–0.8` = balanced — usually best starting point for faces
- `0.9–1.0` = strong likeness, less creative freedom
- Above `1.0` = usually too strong, artifacts appear

**Stacking LoRAs:**
`flux_portrait_v1` already has two LoRAs loaded (add_details + AntiBlur). You can add yours as a third. Keep combined total strength under `1.5`.

**Note:** A Flux-trained LoRA will NOT work in SDXL workflows. Match the workflow to the model you trained on.

---

## Part 7 — Open WebUI (local AI chat)

`http://localhost:3000`

Pick a model from the dropdown at the top of the chat window. Common options:
- **Reasoning/writing/code** → use a larger model like qwen3 or llama3
- **Image understanding** → use a vision-capable model (minicpm-v or similar)
- **Fast simple questions** → use a smaller 3B model

To chat with an image: select a vision model, click the attachment icon, upload your image, then ask about it.

When ComfyUI is actively generating, the chat AI automatically shifts to CPU — responses will be slower during generation. This is normal.

---

## Part 8 — Quick reference

```
ComfyUI ........................ http://localhost:8188
Open WebUI (chat) .............. http://localhost:3000
Start ComfyUI .................. cd ~/ComfyUI && python main.py
Training datasets .............. ./datasets/my_subject/
Training output ................ ./output/
Generated images ............... ~/ComfyUI/output/
LoRAs (Flux) ................... ~/ComfyUI/models/loras/flux/
LoRAs (SDXL) ................... ~/ComfyUI/models/loras/sdxl/
```

**Workflow quick pick:**
| I want to... | Use |
|---|---|
| Generate an image | `SDXL_Default` or `flux_creative_v1` |
| Best quality portrait | `flux_portrait_v1` |
| Generate something fast | `image_z_image_turbo` |
| Use my trained LoRA (SDXL) | `ThinkDiffusion_LoRA` |
| Use my trained LoRA (Flux) | `flux_portrait_v1` |
| Build a face dataset | `face_dataset_builder` |
| Caption images | `caption_batch` (folder) or `caption_single` (one) |
| Train a LoRA | `flux_lora_train` |

**Keyboard shortcuts:**
| Shortcut | Action |
|---|---|
| `Ctrl+Enter` | Queue / generate |
| `Ctrl+Z` | Undo |
| `Ctrl+O` | Open workflow |
| `Ctrl+S` | Save workflow |
| `Space + drag` | Pan canvas |
| `Scroll wheel` | Zoom |
| `Double-click canvas` | Add a new node |

**Troubleshooting:**
| Problem | Fix |
|---|---|
| Red lines on canvas | Model file is missing — check the loader node dropdown |
| CUDA out of memory | Reduce image size or batch size. Close other GPU-heavy apps. |
| Generation frozen | Check the ComfyUI terminal for error messages |
| LoRA looks wrong/burned | Strength too high, or overfit — reduce steps next training run |
| Chat is slow | Normal when ComfyUI is generating — wait for it to finish |
