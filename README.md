# SOTA Open-Source Image Studio (Google Colab Pro Harness)

A ready-to-run Google Colab notebook ([image_studio_colab.ipynb](image_studio_colab.ipynb)) that wraps state-of-the-art open-weights image generation and editing models in a clipboard-friendly interactive studio tailored for **Google Colab Pro ($9.99/month = 100 Compute Units)**.

## Capabilities

1. **Style Transfer (`Image A` in the style of `Image B`)**
   - Paste directly from your clipboard (`Ctrl+V` / `Cmd+V`) or drag-and-drop **Image A** (content/subject) and **Image B** (style reference).
   - Choose a style balance (`Preserve Subject A Strongly`, `Balanced`, or `Strong Style from B`), optional extra guidance, aspect-ratio-matched output resolution, and seed control.
   - Send any result straight to Tab 2 for further prompt-guided refinement with one click.

2. **Prompt-Guided Generation from a Base Image**
   - Paste or upload an existing base image and supply a detailed written description to edit, transform, restyle, or creatively reimagine it.
   - Supports iterative editing (**Use Output as New Base Image**), session history gallery, and optional automatic saving to Google Drive (PNG + JSON recipe).

## Included Open-Weights SOTA Models

| Model Key | Hugging Face Repo | Highlights | Access / License | Recommended Colab Pro GPU |
| :--- | :--- | :--- | :--- | :--- |
| **`qwen-image-2.1`** *(Default)* | `Qwen/Qwen-Image-2.1` | 7B unified DiT + Qwen-VL, up to 10 reference images, native KV caching, sharp style & detail fidelity | **Ungated** (open-weights research/non-commercial) | **L4 (22.5 GB)** or **A100** |
| **`flux-3-image-klein`** | `black-forest-labs/flux-3-image-klein` | 5.6B BFL DiT + Qwen3-VL + built-in prompt upsampler, fast **16-step** distilled multi-ref | **Gated** (FLUX Kommunity License) | **L4** (auto-offload) or **A100** |
| **`flux-3-image-klein-base`** | `black-forest-labs/flux-3-image-klein-base` | 50-step undistilled FLUX 3 Klein with stronger CFG control | **Gated** (FLUX Kommunity License) | **A100** or **L4** (auto-offload) |
| **`flux-2-dev-4bit`** | `diffusers/FLUX.2-dev-bnb-4bit` | Flagship FLUX.2 `[dev]` in official 4-bit NF4 quantization with native multi-ref | **Gated** (FLUX Non-Commercial) | **L4** (auto-offload) or **A100** |
| **`flux-2-klein-4b`** | `black-forest-labs/FLUX.2-klein-4B` | Ultra-fast **4-step** multi-ref model | **Apache 2.0** (ungated) | **T4 (16 GB)** or **L4** |

## Colab Pro ($9.99/mo) GPU Tips

In Colab, select **Runtime → Change runtime type → Hardware accelerator**:

- **NVIDIA L4 (22.5 GB VRAM)** — *Best value (~1.6–1.7 Compute Units/hr ≈ ~60 hours per $9.99).* The harness automatically enables CPU offloading when a model's full BF16 footprint exceeds VRAM so all 5 models run reliably without OOM errors.
- **NVIDIA A100 (40 GB / 80 GB VRAM)** — *Fastest (~5.5–8.5 Compute Units/hr ≈ ~12–18 hours per $9.99).* Runs `Qwen-Image-2.1` and `FLUX 3 Image Klein` fully resident in VRAM.
- **NVIDIA T4 (16 GB VRAM)** — *Budget fallback.* Automatically uses `float16` (since T4 lacks native BF16) and pairs well with `flux-2-klein-4b`.

> **Important:** Colab consumes Compute Units continuously while a GPU runtime stays connected. Always click **Runtime → Disconnect and delete runtime** when done.

## Quick Start

1. Open [Google Colab](https://colab.research.google.com/) and upload `image_studio_colab.ipynb` (or open it directly from your GitHub repo via **File → Open notebook → GitHub**).
2. Set **Runtime → Change runtime type** to **L4** (recommended) or **A100**.
3. Run **Steps 1 → 5** in order:
   - Leave `ENABLE_HF_LOGIN = False` to start immediately with the ungated default **`qwen-image-2.1`**.
   - To use gated Black Forest Labs models (`flux-3-image-klein`, `flux-2-dev-4bit`), accept the model license on Hugging Face, add your Hugging Face token as a Colab Secret named `HF_TOKEN`, and check `ENABLE_HF_LOGIN = True` in Step 2.
4. Click the generated `*.gradio.live` link (or use the inline UI), paste your images with `Ctrl+V` / `Cmd+V`, and generate.
