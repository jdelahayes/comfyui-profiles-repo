# Qwen Image 2.1 Uncensored Omni (ChatR Labs) workflows

## ChatR Labs workflows

Copies of the [ChatR Labs](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized)
example workflows ([`ComfyUI_workflows/`](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized/tree/main/ComfyUI_workflows)),
on the merged model (step 90000), `euler` / `simple` with `ModelSamplingFlux` (dynamic shift without
terminal stretch) and `QwenImage21Cache`, about 1 MP:
- `chatrlabs_qwen_image_2.1_uncensored_35step_t2i.json`: text to image, 35 steps, CFG 5;
- `chatrlabs_qwen_image_2.1_uncensored_35step_i2i.json`: image editing, 35 steps, CFG 5 (output size
  computed from the reference image's aspect ratio, about 1 MP);
- `chatrlabs_qwen_image_2.1_uncensored_turbo_t2i.json`: text to image with the
  [Turbo LoRA](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-LoRA-v0.1)
  (`chatrlabs-omni-turbo-8step-fp32.safetensors`, DMD distillation, rank 64, strength 1.0), 8 steps,
  CFG 1, about 6 to 7× faster;
- `chatrlabs_qwen_image_2.1_uncensored_turbo_i2i.json`: image editing with the Turbo LoRA, 8 steps, CFG 1.

Changes:
- the model is the INT8 ConvRot one (`qwen-image-2.1-step90000-INT8-ConvRot-comfy.safetensors`, default
  variant of the profile) instead of the BF16 safetensors, and the text encoder is the int8 one
  (`qwen3vl_8b_int8_convrot.safetensors`, `qwen_image_2.1-common[int8]`) instead of the bf16 one; the
  images are therefore not bit-identical to the upstream examples;
- the models are referenced in their family subfolder, where the profiles install them
  (`diffusion_models/qwen_image_2.1/chatrlabs/`, `loras/qwen_image_2.1/chatrlabs/`,
  `text_encoders/qwen_image_2.1/`, `vae/qwen_image_2.1/`), with their download links;
- in `turbo_t2i`, the Turbo LoRA is referenced by its published name instead of its training name
  (`qwen21_s90000_dmd_v2-iter600_student_r64.safetensors`, same LoRA);
- in the image editing workflows, `LoadImage` points to ComfyUI's `example.png` instead of `woman.png`
  (not installed by the profile; [download it](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized/blob/main/ComfyUI_workflows/woman.png)
  or load a portrait for the saved prompt);
- node titles translated from Chinese, seed 42 (randomize), output prefixes
  `chatrlabs_qwen_image_2.1_<35step|turbo>_<t2i|i2i>`;
- a "Workflow profiles" node (comfyui-profiles) declares the profile the workflows need:
  `chatrlabs-qwen_image_2.1-uncensored[int8]`, with this repository's `profiles.json` as source, and a note.

The Turbo LoRA also works on the other builds (FP8, NVFP4, GGUF, BF16): pick their file in the loader.
The 4-step Turbo LoRA (`chatrlabs-omni-turbo-4step-fp32.safetensors`, also installed) is used the
same way: pick it in the LoRA loader of the Turbo workflows and set the sampler to 4 steps, CFG 1
(benchmarked by ChatR Labs on the BF16 build only).

## GGUF workflows

`chatrlabs_qwen_image_2.1_uncensored_gguf.json` is a copy of the former ChatR Labs text to image
example workflow (`workflow_example.json`, removed from their repository since: BF16 transformer,
INT8 text encoder, BF16 VAE, verified by ChatR Labs with ComfyUI 0.39.0), for the GGUF builds of the
`chatrlabs-qwen_image_2.1-uncensored` profile.

Changes:
- `UNETLoader` replaced by `Unet Loader (GGUF)` ([ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF),
  installed by the `gguf-*` variants), on the Q4_K_M build
  (`qwen-image-2.1-step90000-Q4_K_M.gguf`, for 6 GB GPUs); pick the file of the installed variant
  in the loader for `gguf-q4_0` (Q4_0), `gguf-q5` (Q5_K_M), `gguf-q6` (Q6_K) or `gguf-q8` (Q8_0);
- the models are referenced in their family subfolder, where the profiles install them:
  `diffusion_models/qwen_image_2.1/chatrlabs/`, `text_encoders/qwen_image_2.1/`,
  `vae/qwen_image_2.1/` (`qwen_image_2.1-common[int8]`);
- 768×1152 instead of 1728×1728 (one of the starting resolutions ChatR Labs recommends; 1728×1728
  needs much more memory), resolution 1024 in `TextEncodeQwenImage21`;
- the explicit example prompt replaced by the neutral one of the ChatR Labs README, seed 42
  (randomize), output prefix `chatrlabs_qwen_image_2.1`;
- a "Workflow profiles" node (comfyui-profiles) declares the profile the workflow needs:
  `chatrlabs-qwen_image_2.1-uncensored[gguf-q4]`, with this repository's `profiles.json` as
  source.

`chatrlabs_qwen_image_2.1_uncensored_gguf_edit.json` is the image edit version of that GGUF
workflow, following the ChatR Labs README ("encode the reference image with the Qwen Image text
encoder in edit mode; the latent comes from that node"): `EmptyLatentImage` removed, a
`LoadImage` (image_1) and the VAE plugged into `TextEncodeQwenImage21`, whose `latent` output
feeds the `KSampler`; resolution 1024 (pixel budget, image_1's aspect ratio is kept), an edit
prompt using `<image1>`, and a note on extra references (image_2 to image_10). Same models and
settings as the text to image workflow.

## Omni LoRA v0.1 on the base model

`qwen_image_2.1_chatrlabs_lora_t2i.json` is the same text to image workflow on the base model
with the [Omni LoRA v0.1](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-LoRA-v0.1)
(rank 128, step 32000): `UNETLoader` on `qwen_image_2.1/qwen_image_2.1_int8_convrot.safetensors`
(`qwen_image_2.1[int8]`), `LoraLoaderModelOnly` at strength 1.0 before `QwenImage21Cache`
(`loras/qwen_image_2.1/chatrlabs/`), 1024×1024 as recommended for the LoRA, and a note. Its
"Workflow profiles" node declares `qwen_image_2.1[int8], chatrlabs-qwen_image_2.1-uncensored[]`:
the base model, plus the LoRA and the shared items of the ChatR Labs profile without a merged
model. Do not use the LoRA on the merged models, which already include step 90000.

Settings kept in these three workflows: 35 steps, CFG 5, `er_sde` / `simple`, negative prompt
`" "` (a single space: an empty one disables true CFG), `QwenImage21Cache`.

The weights and the workflows are under the Qwen Research License Agreement (non-commercial
research and evaluation), copied in `LICENSE.upstream`.
