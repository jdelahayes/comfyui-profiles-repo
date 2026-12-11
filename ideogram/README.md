# Ideogram workflows

Copies of the official ComfyUI templates of
[Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/tree/main/templates),
MIT license (see `LICENSE.upstream`).

Ideogram 4 (`ideogram4` profile, [Comfy-Org/Ideogram-4](https://huggingface.co/Comfy-Org/Ideogram-4)):
- `image_ideogram4_t2i_int8.json` (`image_ideogram4_t2i_int8`): text to image with the int8
  models, `ideogram4[int8]`;
- `image_ideogram4_t2i.json` (`image_ideogram4_t2i`): the same with the fp8 models,
  `ideogram4[fp8]`.

The prompt is a structured JSON caption (scene, style, background, objects with bounding boxes
and hex colors); the "Ideogram4 Caption Prompt Template" subgraph builds the request to paste
into any LLM. Guidance is an asymmetric CFG with the second, "unconditional" model
(`DualModelGuider`), with Quality (48 steps), Default (20) and Turbo presets.

Ideogram 4.6 dev (`ideogram4.6` profile,
[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)):
- `image_ideogram_4_6_text_to_image.json` (`image_ideogram_4_6_text_to_image`): text to image;
- `image_ideogram_4_6_image_edit.json` (`image_ideogram_4_6_image_edit`): picture edit
  described in words (`Reference Multi Latent`), with `Ideogram 4.6 Snapback` that restores the
  pixels the edit should not change.

Both run `Ideogram 4.6 Magic Prompt` (Qwen3-VL-8B + the magic prompt LoRA), which rewrites the
prompt into the caption the model expects; switch its `BOOL` node off to send your own text
verbatim. 12 steps, `Ideogram 4 Scheduler` with the 4.6 settings.

Changes:
- the models are referenced in their subfolder, where the profiles install them:
  `diffusion_models/ideogram4/`, `diffusion_models/ideogram4.6/`, `loras/ideogram4.6/`; the
  Qwen3-VL-8B fp8 text encoder of Ideogram 4 in `text_encoders/qwen3vl/`; the int8 Qwen3-VL-8B
  of Ideogram 4.6, the same file (sha256) as Qwen Image 2.1's, in `text_encoders/qwen_image_2.1/`;
  the FLUX.2 VAE in the shared `vae/flux2/` (`flux2-vae` profile);
- the "Model Storage Location" of the notes shows these subfolders;
- a "Workflow profiles" node (comfyui-profiles) declares the profile the workflow needs
  (`ideogram4[int8]`, `ideogram4[fp8]`, `ideogram4.6[int8]`), with this repository's
  `profiles.json` as source.

The Gemma 4 text encoder listed in the note of `image_ideogram4_t2i` is not used by the
workflow and is not installed. The sample input picture of the edit workflow is not installed:
load your own in `Load Image`. The workflows need a recent ComfyUI (Ideogram 4 / 4.6 nodes).

Variants: `ideogram4[nvfp4]` (Blackwell GPUs only) has no workflow of its own: open
`image_ideogram4_t2i.json`, change its "Workflow profiles" node to `ideogram4[nvfp4]` and use
**Check the workflow's models…** (comfyui-profiles ≥ 0.10); same for `ideogram4.6[bf16]`.

Access: the Ideogram 4.6 repository is gated while 4.6 is in preview: request access on Hugging
Face and set `HF_TOKEN`. The weights of Ideogram 4 and 4.6 are under Ideogram's non-commercial
licenses.
