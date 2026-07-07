# VisualTale — GenAI Video Project

**AI Image, Story & Narrated Video Generator using Generative AI (Fine-Tuned)**

VisualTale is an end-to-end generative AI pipeline that takes a text prompt and produces a fully narrated short video — combining image generation, story generation, text-to-speech narration, and video assembly into a single automated workflow.

> 📓 Originally developed and run on Kaggle: [View the original notebook](https://www.kaggle.com/code/akshafatma/visualtale-genai-video-project)

---

## 🧩 Pipeline

1. **Image Generation** — Generate an image from a text prompt using **SDXL-Turbo** (pretrained diffusion model)
2. **Story Generation** — Generate a short story about the scene using **FLAN-T5**, fully fine-tuned on a custom ~50-example dataset with a low learning rate and few epochs to prevent catastrophic forgetting
3. **Narration** — Convert the story to narrated audio using **gTTS** (Google Text-to-Speech)
4. **Video Assembly** — Combine the image and narration into a video using **ffmpeg**
5. **Reporting** — Log and report timing for each stage of the pipeline

---

## ⚙️ Tech Stack

| Component | Tool / Model |
|---|---|
| Image generation | SDXL-Turbo |
| Story generation | FLAN-T5 (fully fine-tuned) |
| Text-to-speech | gTTS |
| Video assembly | ffmpeg |

---

## 🔧 A Note on the Fine-Tuning Approach

This project initially attempted **LoRA** (parameter-efficient fine-tuning), which freezes the base model and trains small adapter layers instead of the full model — generally the safer, more modern approach. However, the `peft` library (which provides LoRA) had a persistent dependency conflict in the Kaggle environment that repeatedly broke GPU support entirely.

Rather than risk losing GPU access before a live demo, the practical decision was made to use **full fine-tuning with a deliberately low learning rate (5e-5) and few epochs (3)** on an expanded ~50-example dataset. This avoids catastrophic forgetting (which happened in earlier testing with an overly aggressive learning rate) without depending on a broken library.

This was a real engineering tradeoff: choosing a more reliable, slightly less elegant technique over a fragile one, given real deployment constraints.

---

## 🚀 How to Run

1. Clone this repository:
```bash
   git clone https://github.com/fatmaaksha799-ops/visualtale-genai-video-project.git
   cd visualtale-genai-video-project
```
2. Open `visualtale-genai-video-project.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3. Install the required libraries (see the first cells of the notebook for exact package installs).
4. Run the cells in order — the notebook will generate the image, story, narration, and final video, along with timing reports for each stage.

> ⚠️ Note: This notebook was originally built for the Kaggle environment (GPU-enabled). Some install steps or paths may need adjustment to run locally or in Colab.

---

## 📌 Project Highlights

- Combines multiple generative AI modalities (image, text, audio, video) into one pipeline
- Demonstrates practical engineering decision-making under real constraints (dependency conflicts, GPU stability)
- Fully fine-tuned language model with deliberate hyperparameter choices to avoid catastrophic forgetting
