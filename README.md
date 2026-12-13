# comfyui-profiles-repo

Profiles file and workflows for [comfyui-profiles](https://github.com/jdelahayes/comfyui-profiles),
the **Profiles** panel for ComfyUI. A profile lists everything a use case needs (models, custom
nodes, workflows) and installs it in one go.

- `profiles.json`: the profiles (format: see the
  [comfyui-profiles README](https://github.com/jdelahayes/comfyui-profiles#format) and its JSON
  schema);
- one folder per model family for the workflows the profiles install (see [Workflows](#workflows)).

## Usage

In ComfyUI, with comfyui-profiles installed: **Profiles** tab → **From a URL…**, then paste

```
https://github.com/jdelahayes/comfyui-profiles-repo/raw/refs/heads/main/profiles.json
```

The workflows of this repository carry a **Workflow profiles** node that declares the profile
they need, with this URL as source: opening one is enough to find out what to install.

Models are installed in a subfolder named after their family (`diffusion_models/krea2/`,
`text_encoders/flux3-klein/`, `vae/moss-image/`...), so that families sharing file names
(`flux2-vae.safetensors`, Qwen text encoders) don't collide. A file that is identical (same
sha256) in several families is installed once, in a shared folder:
- `text_encoders/qwen3vl/` (`qwen3vl-4b`): the Qwen3-VL-4B text encoder of Krea 2, FLUX.3 [klein]
  (int8), Fibo 2.0 and RMBG 3.0;
- `vae/flux2/` (`flux2-vae`): the FLUX.2 VAE of FLUX.2 [klein], FLUX.3 [klein], MOSS-Image,
  Fibo 2.0, RMBG 3.0 and Ideogram 4 / 4.6;
- `vae/qwen-image/` (`qwen-image-vae`): the Qwen Image VAE of Krea 2 and Qwen Image Edit 2511;
- `text_encoders/qwen3.5/` (`qwen3.5-9b`): the Qwen3.5-9B text encoder of MOSS-Image and the
  prompt enhancer of MiniMax H3 Image;
- `text_encoders/qwen_image_2.1/`: the Qwen3-VL-8B text encoder (int8, bf16) of Qwen Image 2.1,
  also declared by `ideogram4.6` and `ausboss-fibo2`;
- `text_encoders/qwen3-4b/`: the bf16 Qwen3-4B text encoder of FLUX.2 [klein] 4B and Z-Image
  Turbo, declared in both profiles (it is not used by all their variants).

The models carry their `sha256` (written by `comfy_profiles.py sizes`): the validation of this
repository refuses the same file installed in two different places.

### Variants

Most profiles come in several precisions: `int8`, `fp8`, `nvfp4` (Blackwell GPUs only),
`w4a8`, `bf16`. Choose one with brackets (`krea2-turbo[bf16]`); without them, the profile's
default variant is used (the first one listed below). Workflows are provided for the default
variant only: for another one, change it in the workflow's **Workflow profiles** node and use
**Check the workflow's models…** (comfyui-profiles ≥ 0.10).

### Access

- **FLUX.2 [klein] 9B, FLUX.3 [klein]**: gated Hugging Face repositories, accept the license
  on Hugging Face and set `HF_TOKEN` (the FLUX.2 [klein] 4B is not gated).
- **Ideogram 4.6**: gated Hugging Face repository while 4.6 is in preview, request access and
  set `HF_TOKEN`.
- **CivitAI** models (`krea2-heretic`, `krea2-loras-purplelady`, `krea2-loras-adel_ai`, `krea2-style-edit`): set `CIVITAI_TOKEN`.

## Profiles

Sizes include the inherited profiles (`extends`). The `*-common` profiles are only building
blocks for the others.

| Profile | Contents | Variants (size) |
|---|---|---|
| `comfyui-common` | Common custom nodes (KJNodes, rgthree, RES4LYF, VideoHelperSuite, AusBoss...), inherited by every profile | – |
| `minimax-h3-fl2va` | MiniMax H3 FL2VA | int8 (52.2 GB), bf16 (124.3 GB) |
| `minimax-h3-ref2va` | MiniMax H3 Ref2VA | int8 (52.2 GB), bf16 (124.3 GB) |
| `minimax-h3-all` | `minimax-h3-fl2va` + `minimax-h3-ref2va` | int8 (73.2 GB), bf16 (190.6 GB) |
| `minimax-h3-pika-flex` | `minimax-h3-all` + Pika H3 Flex LoRAs (FL2VA and Ref2VA), with the official templates: text, first/last frame, references to video | int8 (77.1 GB), bf16 (194.5 GB) |
| `dmad-minimax-h3` | MiniMax H3 FL2VA in 4 steps with the [DMAD](https://huggingface.co/ZhengmingYu/DMAD) `4step_full_critic` and `8step_full_critic` LoRAs, with their workflows (text to video with audio: 15 s in 4 or 8 steps, 5 s on 8 GB GPUs); MiniMax H3 Community License (excludes EU, UK, South Korea, USA) | int8 (56.2 GB), bf16 (128.2 GB) |
| `ashmotv-h3-style-transfer` | `minimax-h3-ref2va` + [H3 Style Transfer LoRA](https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA) by Ashmotv: a video of the prompt's content in the style of a reference image or video (DS-1080, v1.1-1600 and the two experimental merges), without a workflow; MiniMax H3 Community License | int8 (52.8 GB), bf16 (124.9 GB) |
| `minimax-h3-image` | MiniMax H3 Image: text to image and image edit, with the official templates (prompt enhancer Qwen3.5-9B w4a8) | int8 (56.6 GB), w4a8 (48.2 GB), bf16 (100.3 GB) |
| `ausboss-minimax-h3-image` | MiniMax H3 Image Generate + Edit workflow by AusBoss (4/16 MP, 8 pictures, auto prompt, 2-step pDMD LoRA, SeedVR2 2x) with the int8 text encoder, without the base model (with `minimax-h3-image[int8]`) | 5.9 GB |
| `ashmotv-h3-style-transfer-image` | `minimax-h3-image` + [H3 Style Transfer LoRA](https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA) by Ashmotv: a picture edited in the style of a reference picture, LCM sampler, with its workflow, H3-Video-LoRA-Loader-for-Image and AusBoss nodes; MiniMax H3 Community License | int8 (56.8 GB), w4a8 (48.4 GB), bf16 (100.5 GB) |
| `minimax-h3-hybrid-int8` | MiniMax H3 Hybrid (smhfacct) | 52.2 GB |
| `minimax-h3-obvpm-r2v` | MiniMax H3 OBVPM Timeline R2V, with its workflows (+ `sam3.1`; DMAD, Pika Flex, anti-burn LoRAs, 2D and Steppe latent upscalers, RIFE) | 80.3 GB |
| `flux2-vae` | FLUX.2 VAE shared by FLUX.2 [klein], FLUX.3 [klein], MOSS-Image and Fibo 2.0, in `vae/flux2/` | 336 MB |
| `qwen-image-vae` | Qwen Image VAE shared by Krea 2 and Qwen Image Edit 2511, in `vae/qwen-image/` | 254 MB |
| `qwen3.5-2b` | Qwen3.5-2B bf16 in `text_encoders/qwen3.5/`: lighter prompt writer (Generate Text) than the 9B, fits in 6 GB of VRAM; pick it in the prompt enhancer loader | 4.5 GB |
| `qwen3vl-4b` | Qwen3-VL-4B text encoder shared by Krea 2, FLUX.3 [klein] (int8) and Fibo 2.0, in `text_encoders/qwen3vl/` | int8 (4.9 GB), fp8 (5.2 GB), bf16 (8.9 GB) |
| `qwen3.5-9b` | Qwen3.5-9B text encoder shared by MOSS-Image and MiniMax H3 Image (prompt enhancer), in `text_encoders/qwen3.5/` | w4a8 (7.3 GB), int8 (9.7 GB), bf16 (19.3 GB) |
| `krea2-turbo` | Krea 2 Turbo | int8 (18.9 GB), fp8 (18.9 GB), bf16 (35.7 GB) |
| `krea2-raw` | Krea 2 Raw + turbo LoRA | int8 (19.3 GB), fp8 (19.4 GB), bf16 (36.1 GB) |
| `krea2-styles` | Krea 2 Turbo + 10 official style LoRAs, including Ostris style_reference (with ComfyUI-Krea2-Ostris-Edit) | int8 (23.5 GB), fp8 (23.6 GB), bf16 (40.3 GB) |
| `krea2-heretic` | Krea 2 Turbo + uncensored text encoders and LoRAs | int8 (33.7 GB), fp8 (23.8 GB), bf16 (40.6 GB) |
| `krea2-loras-purplelady` | Krea 2 Turbo + [purplelady](https://civitai.com/user/purplelady)'s LoRAs | int8 (20.2 GB), fp8 (20.3 GB), bf16 (37.0 GB) |
| `krea2-loras-adel_ai` | 13 [Adel_AI](https://civitai.com/user/Adel_AI) illustration LoRAs for Krea 2 (Cubism, Damos, Dufour, Factory, French, Illustrator, Klee, Koria, Richard, Sam, Sketching, Smoker, Smook), without a base model | 3.0 GB |
| `krea2-style-edit` | Style transfer by editing, consistent with the source (face, expression, pose, framing): Kreamania v9 ([Adel_AI](https://civitai.com/user/Adel_AI)), Krea 2 Identity Edit LoRA and comfyui-krea2edit nodes, style instruction written by hand or by Generate Text from a reference image, Adel_AI illustration LoRAs (`krea2-loras-adel_ai`), Krea2T-Enhancer, AusBoss and Comfyroll nodes, with its workflow (comfyui-profiles ≥ 0.15) | 23.7 GB |
| `krea2-style-edit-controlnet` | `krea2-style-edit` + depth ControlNet, on Kreation v4b: the depth map of the source locks the shapes ([comfyui-krea2-controlnet](https://github.com/facok/comfyui-krea2-controlnet), [Patil](https://huggingface.co/Patil/Krea-2-depth-controlnet) depth Control LoRA, Depth Anything V2), with its workflow | 38.0 GB |
| `flux2-klein-9b` | FLUX.2 [klein] 9B distilled: text to image, multi-reference edit | fp8 (18.7 GB), kv-fp8 (19.1 GB), nvfp4 (13.1 GB), bf16 (35.1 GB), gguf (12.3 GB, for GPUs of 8 GB and more) |
| `flux2-klein-base-9b` | FLUX.2 [klein] Base 9B, not distilled | fp8 (18.8 GB), nvfp4 (13.2 GB), bf16 (35.1 GB), gguf (12.3 GB) |
| `flux2-klein-4b` | FLUX.2 [klein] 4B distilled (Apache 2.0): text to image, multi-reference edit | fp8 (12.7 GB), nvfp4 (6.9 GB), bf16 (16.4 GB) |
| `flux2-klein-base-4b` | FLUX.2 [klein] Base 4B, not distilled | fp8 (12.7 GB), nvfp4 (6.9 GB), bf16 (16.4 GB), gguf (7.9 GB, for 6–8 GB GPUs) |
| `flux2-klein-4b-all` | `flux2-klein-4b` + `flux2-klein-base-4b` in bf16, with the text to image template comparing them | 24.1 GB |
| `flux3-klein` | FLUX.3 [klein] distilled: text to image, edit with up to 10 references | int8 (17.7 GB), nvfp4 (17.2 GB), bf16 (39.1 GB) |
| `flux3-klein-base` | FLUX.3 [klein] Base, not distilled | int8 (17.7 GB), nvfp4 (17.2 GB), bf16 (39.1 GB) |
| `moss-image` | MOSS-Image SFT: text to image, with bounding boxes, image edit (edit LoRA), color and depth control (control LoRA, MoGe 3 depth estimation) | w4a8 (16.5 GB), int8 (18.9 GB), bf16 (33.2 GB) |
| `moss-image-base` | MOSS-Image Base | w4a8 (13.3 GB), int8 (15.7 GB), bf16 (30.1 GB) |
| `ausboss-moss-image` | MOSS-Image workflow by AusBoss: speed LoRAs, SeedVR2, AusBoss nodes, without the base model (with `moss-image[int8]`) | 6.3 GB |
| `seedvr2` | SeedVR2 3B int8 and its VAE: 2x upscale of the AusBoss workflows | 4.0 GB |
| `seedvr2-7b` | SeedVR2 7B int8 and its VAE: more faithful upscale than the 3B, slower and heavier in VRAM (pick it in the SeedVR2 loader) | 8.8 GB |
| `sam3.1` | SAM 3.1: segmentation of a named or clicked thing, for the masks of the AusBoss workflows | 1.7 GB |
| `z-image-turbo` | Z-Image Turbo: text to image in 8 steps, 2K upscale | int8 (12.2 GB), nvfp4 (8.4 GB), bf16 (20.8 GB) |
| `z-image-turbo-controlnet` | Z-Image Turbo + Fun ControlNets (Union, Union 2.1 lite, Tile 2.1 lite) | int8 (19.4 GB), nvfp4 (15.5 GB), bf16 (27.9 GB) |
| `fibo2-dev` | Fibo 2.0 (BRIA AI) Dev: text to image, with the turbo LoRA; non-commercial license (CC BY-NC 4.0) | int8 (15.6 GB), bf16 (27.7 GB) |
| `fibo2-edit-turbo` | Fibo 2.0 Edit Turbo: image edit in 4 steps; non-commercial license (CC BY-NC 4.0) | int8 (13.6 GB), bf16 (25.7 GB) |
| `ausboss-fibo2` | FIBO 2.0 Generate + Edit workflow by AusBoss: Qwen3-VL 8B (auto prompt), SeedVR2, AusBoss nodes, without the base model (with `fibo2-edit-turbo[int8]`) | 13.3 GB |
| `rmbg3` | [RMBG 3.0](https://huggingface.co/briaai/RMBG-3.0-Comfy) (BRIA AI): background removal with a soft alpha matte (hair, glass, veils), 4 steps, with the official template (auto matting prompt by Qwen3-VL-4B); non-commercial license (CC BY-NC 4.0) | int8 (13.6 GB), bf16 (25.7 GB) |
| `ideogram4` | Ideogram 4: text to image from structured JSON captions (typography, layout), asymmetric CFG with the unconditional model, with the official templates (int8, fp8); Ideogram non-commercial license | int8 (30.1 GB), fp8 (29.5 GB), nvfp4 (17.6 GB) |
| `ideogram4.6` | Ideogram 4.6 dev (preview, gated): text to image and image edit in 12 steps, Magic Prompt (Qwen3-VL-8B + LoRA), Snapback, with the official templates (image edit: AusBoss crop nodes, optional Realism Engine LoRA); Ideogram 4.6 non-commercial license | int8 (21.2 GB), bf16 (38.4 GB) |
| `qwen_image_2.1-turbo` | Qwen Image 2.1 Turbo | int8 (26.8 GB), bf16 (41.9 GB) |
| `qwen_image_2.1` | Qwen Image 2.1 | int8 (26.8 GB), bf16 (41.9 GB) |
| `chatrlabs-qwen_image_2.1-uncensored` | [Qwen Image 2.1 Uncensored Omni](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized) by ChatR Labs (Omni LoRA merged, 35 steps, CFG 5), with the Qwen Image 2.1 int8 text encoder, the Turbo LoRAs (8 or 4 steps, CFG 1), ChatR Labs' workflows (text to image and editing, 35 steps or Turbo) and the Omni LoRA v0.1 (for the base `qwen_image_2.1`); non-commercial license (Qwen Research) | int8 (28.8 GB), fp8 (28.6 GB), nvfp4 (25.7 GB), gguf-q4_0 (25.7 GB, lightest), gguf-q4 (26.0 GB, for 6 GB GPUs), gguf-q5 (26.7 GB), gguf-q6 (27.5 GB), gguf-q8 (29.2 GB, near lossless), bf16 (35.7 GB) |
| `ausboss-qwen_image_2.1` | The 12 Qwen Image 2.1 workflows by AusBoss, with everything they need: full and turbo int8 models, AusBoss, Viggle, Pruna T8 and BFS LoRAs, AusBoss nodes (Inpaint and Cut Out + Remove also need `sam3.1`) | 36.3 GB |
| `alissonerdx-bfs` | [BFS: Best Face Swap](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap) LoRAs and workflows, without the base model (see below) | qwen_2.1 (1.3 GB), krea2 (1.8 GB), flux2-klein-4b (1.8 GB), flux2-klein-9b (994 MB) |
| `qwen_image_edit_2511-turbo` | Qwen Image Edit 2511 + Lightning 4 steps and edit LoRAs, with the official templates: image edit, camera angles, action poses | int8 (31.6 GB) |
| `yue2-3b` | YuE2 3B, music generation | int8 (5.3 GB) |

`comfy_profiles.py list` (or the panel) shows the full, up-to-date list with descriptions.

`alissonerdx-bfs` gathers the BFS LoRAs and workflows, with one variant per base model
(`qwen_2.1`, `krea2`, `flux2-klein-4b`, `flux2-klein-9b`; Qwen Image Edit... to come). It does
not install the base model: install it with the profile of its family, e.g.
`qwen_image_2.1[int8],alissonerdx-bfs[qwen_2.1]` or `krea2-turbo[int8],alissonerdx-bfs[krea2]`,
which is what the workflows declare.

## Workflows

| Folder | Profiles | Origin |
|---|---|---|
| [`flux2/klein/`](flux2/klein/) | `flux2-klein-9b`, `flux2-klein-base-9b`, `flux2-klein-4b`, `flux2-klein-base-4b`, `flux2-klein-4b-all` | Official ComfyUI templates (MIT) |
| [`flux3/klein/`](flux3/klein/) | `flux3-klein`, `flux3-klein-base` | Official Black Forest Labs workflows (MIT) |
| [`moss/`](moss/) | `moss-image`, `moss-image-base` | Official ComfyUI templates (MIT) |
| [`moss/ausboss/`](moss/ausboss/) | `ausboss-moss-image` (with `moss-image[int8]`) | MOSS-Image text to image by AusBoss (4/8/50 steps, img2img, SeedVR2 2x) |
| [`z-image/`](z-image/) | `z-image-turbo`, `z-image-turbo-controlnet` | Official ComfyUI templates (MIT) |
| [`fibo2/`](fibo2/) | `fibo2-dev`, `fibo2-edit-turbo` | Written for this repository (no official template yet) |
| [`fibo2/ausboss/`](fibo2/ausboss/) | `ausboss-fibo2` (with `fibo2-edit-turbo[int8]`) | FIBO 2.0 edit or text to image by AusBoss (4 steps, auto prompt, SeedVR2 2x) |
| [`rmbg3/`](rmbg3/) | `rmbg3` | Official ComfyUI template (MIT) |
| [`ideogram/`](ideogram/) | `ideogram4`, `ideogram4.6` | Official ComfyUI templates (MIT) |
| [`h3/dmad/`](h3/dmad/) | `dmad-minimax-h3` | DMAD workflows by Zhengming Yu (text to video with audio, 4/8 steps, 8 GB GPUs) |
| [`h3/obvpm/`](h3/obvpm/) | `minimax-h3-obvpm-r2v` | OBVPM Timeline R2V |
| [`h3/image/`](h3/image/) | `minimax-h3-image` | Official ComfyUI templates (MIT) |
| [`h3/image/ausboss/`](h3/image/ausboss/) | `ausboss-minimax-h3-image` (with `minimax-h3-image[int8]`) | MiniMax H3 Image generate + edit by AusBoss (4/16 MP, up to 8 pictures, auto prompt, 2-step LoRA, SeedVR2 2x) |
| [`h3/image/ashmotv/`](h3/image/ashmotv/) | `ashmotv-h3-style-transfer-image` | Style transfer with Ashmotv's LoRA on MiniMax H3 Image (official edit template, LCM sampler, AusBoss crop nodes) |
| [`h3/pika/`](h3/pika/) | `minimax-h3-pika-flex` | Official ComfyUI templates (MIT) |
| [`qwen_image_2.1/ausboss/`](qwen_image_2.1/ausboss/) | `ausboss-qwen_image_2.1` (and `sam3.1` for Inpaint, Cut Out + Remove) | Qwen Image 2.1 workflows by AusBoss (generate + edit, outpaint, inpaint, swaps, upscale) |
| [`qwen_image_2.1/chatrlabs/`](qwen_image_2.1/chatrlabs/) | `chatrlabs-qwen_image_2.1-uncensored[int8]`, `[gguf-q4_0]`, `[gguf-q4]`, `[gguf-q5]`, `[gguf-q6]`, `[gguf-q8]`; `qwen_image_2.1[int8]` with `chatrlabs-qwen_image_2.1-uncensored[]` (LoRA) | ChatR Labs workflows (text to image and editing, 35 steps or Turbo LoRA 8 steps), GGUF version of their former example workflow, an image edit workflow made from it, and text to image with the Omni LoRA v0.1 on the base model (Qwen Research license) |
| [`qwen_image_2.1/alissonerdx_bfs/`](qwen_image_2.1/alissonerdx_bfs/) | `alissonerdx-bfs[qwen_2.1]` (with `qwen_image_2.1[int8]`) | BFS workflows by Alissonerdx (MIT) |
| [`flux2/klein/alissonerdx_bfs/`](flux2/klein/alissonerdx_bfs/) | `alissonerdx-bfs[flux2-klein-4b]`, `alissonerdx-bfs[flux2-klein-9b]` (with `flux2-klein-4b[fp8]`, `flux2-klein-9b[fp8]`) | BFS workflows by Alissonerdx (MIT) |
| [`krea2/alissonerdx_bfs/`](krea2/alissonerdx_bfs/) | `alissonerdx-bfs[krea2]` (with `krea2-turbo[int8]`) | BFS workflows by Alissonerdx (MIT) |
| [`krea2/style_transfer/`](krea2/style_transfer/) | `krea2-style-edit`, `krea2-style-edit-controlnet` | Style transfer by editing (Kreamania v9 / Kreation v4b, Krea 2 Identity Edit LoRA, consistent with the source), optionally with a depth ControlNet |
| [`krea2/ostris/`](krea2/ostris/) | `krea2-styles` | Ostris template for the Krea 2 style reference LoRA (MIT) |
| [`krea2/`](krea2/) | `krea2-heretic` (declared in the workflow, not installed by the profile) | Krea 2 text to image (ThinkingLLM + ClownSharkSampler) |

In the copies of official workflows, the models are referenced in their family subfolder; each
folder's README lists the changes, and the upstream license is kept in `LICENSE.upstream`.
