# RMBG 3.0 workflow

Copy of the official ComfyUI template of
[Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/tree/main/templates)
(`utility_rmbg3_remove_background`), MIT license (see `LICENSE.upstream`):
- `utility_rmbg3_remove_background.json`: background removal with a soft grayscale alpha matte
  (hair, glass, veils and liquids keep their transparency); outputs the RGBA foreground, the
  background without the subject and the matte. The matting instruction is written from the image
  by `Generate Text` (same Qwen3-VL-4B), with an optional note on the subject's material.

Changes:
- the models are referenced in their subfolder: `diffusion_models/rmbg3/`, where the `rmbg3`
  profile installs them; the Qwen3-VL-4B text encoder and the FLUX.2 VAE, the same files (sha256)
  as those of [briaai/RMBG-3.0-Comfy](https://huggingface.co/briaai/RMBG-3.0-Comfy), are in the
  shared `text_encoders/qwen3vl/` and `vae/flux2/` folders (`qwen3vl-4b`, `flux2-vae` profiles);
- the "Model Storage Location" of the note shows these subfolders;
- a "Workflow profiles" node (comfyui-profiles) declares the profile the workflow needs:
  `rmbg3[int8]`, with this repository's `profiles.json` as source.

The sample input image (`withered_hydrangeas_still_life_vintage_lit.png`) is not installed: load
your own picture in `source_image`. The workflow needs ComfyUI with Fibo 2.0 support
(`TextEncodeFibo2`).

The workflow uses the files of the default variant `int8` (int8 diffusion model and text
encoder). For `bf16`, change it in the workflow's "Workflow profiles" node (`rmbg3[bf16]`) and
use **Check the workflow's models…** (comfyui-profiles ≥ 0.10).

The weights are under the CC BY-NC 4.0 license (BRIA AI): non-commercial use only.
