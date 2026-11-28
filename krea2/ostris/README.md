# Krea 2 style reference (Ostris)

Copy of the `workflow/Krea2_Ostris_Edit.json` template from
[ostris/ComfyUI-Krea2-Ostris-Edit](https://github.com/ostris/ComfyUI-Krea2-Ostris-Edit) (MIT),
to use with the [Krea 2 style reference LoRA](https://huggingface.co/ostris/krea2_turbo_style_reference):
the image loaded in `Load Image` gives the style, the prompt describes the content.
No trigger word.

Changes:
- the models are referenced where `krea2-styles` installs them: the int8 files of `krea2-turbo`
  (`krea2/krea2_turbo_int8_convrot`, `qwen3vl/qwen3vl_4b_int8_convrot`,
  `qwen-image/qwen_image_vae`) and the LoRA in `loras/krea2/style/` (the original pointed to
  `my_awesome_lora.safetensors`);
- the prompt is the one from the LoRA's model card (the original was an edit instruction);
- a "Workflow profiles" node (comfyui-profiles) declares `krea2-styles`, with this repository's
  `profiles.json` as source.

Settings: 10 steps, euler/simple, cfg 1. Without the LoRA, the model copies the content of the
reference instead of its style.
