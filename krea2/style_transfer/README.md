# Krea 2 style transfer by editing

`krea2_style_edit.json` restyles a source image after a style image while keeping it consistent
(face, expression, pose, accessories, framing). Profile: `krea2-style-edit`.

Written for this repository:
- base model [Kreamania](https://civitai.com/models/2729631) v9 int8 (Adel_AI), with the
  [Krea2T-Enhancer](https://github.com/capitan01R/ComfyUI-Krea2T-Enhancer) node (strength 0.15);
  it is not the primary file of its CivitAI version, hence `civitai_file` in the profile
  (comfyui-profiles ≥ 0.15: an older version would install the primary file, the fp8 one, under
  this name);
- the source and style images are loaded with the **Image Crop + Rotate + Pad** node of
  [ComfyUI-AusBoss](https://github.com/ausboss/ComfyUI-AusBoss), to crop or pad them in the node,
  then scaled to 1 MP;
- the source image is the reference of an edit, with the
  [Krea 2 Identity Edit](https://huggingface.co/conradlocke/krea2-identity-edit) LoRA v2 and the
  [comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit) nodes (source latent as
  in-context tokens, `ref_boost` 1, grounded instruction encoding, source pre-encoded at the size
  of the target latent), from an empty latent at denoise 1 (10 steps, cfg 1, er_sde, simple);
- LoRAs in a Pixaroma LoRA loader: the identity edit LoRA and the illustration LoRAs of
  [Adel_AI](https://civitai.com/user/Adel_AI) (KreaFactory on; KreaDufour, KreaSam, KreaDamos,
  KreaCubism, KreaSmoker, KreaSketching, KreaRichard, KreaIllustrator off, to switch on as
  needed; the profile installs the 13 LoRAs of `krea2-loras-adel_ai`, so the others can be added
  to the loader); their trigger words are put before the instruction;
- the style comes through the instruction, chosen with a **Text Input Switch** node
  ([Comfyroll](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes)): input 1 (the default) is
  a **Generate Text** node (Krea 2's Qwen3-VL text encoder, thinking on) that looks at the style
  image and writes "Restyle this photo as ..."; input 2 is a text box for a hand-written
  instruction (empty), which follows the reference more closely (e.g. with "white background,
  solid black shadows"); the instruction sent to the edit, after the trigger words, is shown in
  the **Generated edit instruction** node;
- the result is shown next to the source in an **Image Compare** node (Pixaroma), which keeps
  it in ComfyUI's temp folder only: save it from the node, or add a Save Image node.

Tested (Krea 2 Turbo int8, a photo portrait restyled after a flat vector illustration), and not
kept:
- image to image (source as a noised starting point) with the
  [ComfyUI-Krea2-StyleTransfer](https://github.com/nkxx188/ComfyUI-Krea2-StyleTransfer) node: the
  denoise trades the likeness of the source against the style, and a low denoise leaks the content
  of the style image; on top of the edit patch, the node has no visible effect (even at
  `style_strength` 1.5);
- the official `krea2_style_reference` LoRA (`krea2-styles`) used as image to image (denoise
  0.6-0.75, style image as reference latent): neither the style nor the face.

## With a depth ControlNet

`krea2_style_edit_controlnet.json` (profile `krea2-style-edit-controlnet`) is an earlier version of
`krea2_style_edit.json` (base model [Kreation](https://civitai.com/models/2838525) v4b int8,
installed by this profile; images loaded with Load Image; style instruction always written by
Generate Text) with the depth ControlNet block of Adel_AI's workflow (embedded in the samples of the illustration
LoRAs): the depth map of the source (Depth Anything V2 Large, from
[comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux), which downloads it
on first use) is encoded with the VAE (`grayscale`, `per_image_minmax`, at the size of the
latent) and applied with the [Patil](https://huggingface.co/Patil/Krea-2-depth-controlnet) depth
Control LoRA and the [comfyui-krea2-controlnet](https://github.com/facok/comfyui-krea2-controlnet)
nodes, between the LoRAs and the edit patch. Lower the Control LoRA strength if the style is
flattened too much; bypass the Control LoRA and Control Apply nodes to go back to the workflow
without ControlNet.

## Identity Edit v2

Both workflows use the v2 of the identity edit LoRA (`krea2_identity_edit_v2`), with `ref_boost` 1
(`krea2_style_edit.json`) and 2 (`krea2_style_edit_controlnet.json`) (v1.2: 10 and 6). Compared with v1.2 at the same settings, v2 keeps the face and expression much
closer to the source; it holds the identity on its own, so `ref_boost` can go down to 1-2, which
lets more of the style through (at 5, the result stays close to a retouched photo). The v2
LoRA was released with comfyui-krea2edit 2.0, which the profile installs from its git repository.
