# Krea 2 style transfer by editing

`krea2_style_edit.json` restyles a source image after a style image while keeping it consistent
(face, expression, pose, accessories, framing). Profile: `krea2-style-edit`.

Written for this repository:
- base model [Kreation](https://civitai.com/models/2838525) v4b int8 (Adel_AI), with the
  [Krea2T-Enhancer](https://github.com/capitan01R/ComfyUI-Krea2T-Enhancer) node; it is not the
  primary file of its CivitAI version, hence `civitai_file` in the profile (comfyui-profiles ≥ 0.15:
  an older version would install the primary file, `Kreation_V4b_int8_convrot_script_B`, under
  this name);
- the source image is the reference of an edit, with the
  [Krea 2 Identity Edit](https://huggingface.co/conradlocke/krea2-identity-edit) LoRA v1.2 and the
  [comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit) nodes (source latent as
  in-context tokens, `ref_boost` 10, grounded instruction encoding), from an empty latent at
  denoise 1 (10 steps, cfg 1, er_sde, beta57);
- LoRAs in a Pixaroma LoRA loader: the identity edit LoRA and the illustration LoRAs of
  [Adel_AI](https://civitai.com/user/Adel_AI) (KreaKoria on; KreaFactory, KreaDufour, KreaSam
  off, to switch on as needed); their trigger words are put before the instruction;
- the style comes through the instruction: a **Generate Text** node (Krea 2's Qwen3-VL text
  encoder, thinking on) looks at the style image and writes "Restyle this photo as ... Keep the
  same person, face, pose, expression, hair and composition."; to write or retouch it, disconnect
  the prompt input of the **Edit instruction** node and type it there. A hand-written instruction
  (e.g. with "white background, solid black shadows") follows the reference more closely.

Tested (Krea 2 Turbo int8, a photo portrait restyled after a flat vector illustration), and not
kept:
- image to image (source as a noised starting point) with the
  [ComfyUI-Krea2-StyleTransfer](https://github.com/nkxx188/ComfyUI-Krea2-StyleTransfer) node: the
  denoise trades the likeness of the source against the style, and a low denoise leaks the content
  of the style image; on top of the edit patch, the node has no visible effect (even at
  `style_strength` 1.5);
- the official `krea2_style_reference` LoRA (`krea2-styles`) used as image to image (denoise
  0.6-0.75, style image as reference latent): neither the style nor the face.
