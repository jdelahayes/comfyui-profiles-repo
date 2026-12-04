# MiniMax H3 Image style transfer (Ashmotv LoRA, LCM sampler)

`image_minimax_h3_style_transfer_lcm.json` edits a source picture (`<Picture 1>`) in the style of a
reference picture (`<Picture 2>`) with MiniMax H3 Image and Ashmotv's
[H3 Style Transfer LoRA](https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA), a LoRA trained
for MiniMax H3 Ref2VA (video). It is built from the official image edit template
(`../image_minimax_h3_image_edit.json`, MIT, see `../LICENSE.upstream`).

Changes from the template:
- the LoRA `Style_transfer_DS_step1080` (strength 1.0) is loaded by the **H3 Video LoRA for H3
  Image** node of
  [H3-Video-LoRA-Loader-for-Image](https://github.com/DeepNeuralNerd/H3-Video-LoRA-Loader-for-Image)
  (DeepNeuralNerd), which drops the LoRA entries for the audio branch and the video output layer
  that MiniMax H3 Image does not have; `Style_transfer_v1.1_AIToolkit_step1600` (1.3) is in a
  bypassed Pixaroma LoRA loader, to try instead;
- the two pictures go through the AusBoss **Image Crop Rotate Pad** nodes (crop, 16 MP resize);
  the result is saved by the AusBoss **Save Image** node and shown next to the source picture in
  an AusBoss **Compare** node;
- the prompt starts with `Styl3_transf3r, Use <Picture 2> as the exact style reference.`; it is
  written by hand, or by the Qwen3.5-9B prompt enhancer (switch in the workflow);
- the `KSampler` is replaced by a `SamplerCustomAdvanced` fed by `RandomNoise`, `CFGGuider`
  (cfg 1), `BasicScheduler` (`simple`, 6 steps) and **`SamplerLCM`** (`s_noise` 1.1,
  `s_noise_end` 0.9: the noise LCM injects back between steps, at the start and at the end of
  sampling; a note in the workflow explains them, with 1.0 / 1.0 then 1.0 / 0.85 at a fixed seed
  as starting points);
- a "Workflow profiles" node (comfyui-profiles) declares `ashmotv-h3-style-transfer-image[int8]`,
  with this repository's `profiles.json` as source.

The `ashmotv-h3-style-transfer-image` profile extends `minimax-h3-image` with the same variants
(int8, w4a8, bf16): the base model, text encoder, VAE and prompt enhancer come with it. It adds
the two LoRAs (in `loras/h3/ashmotv/`, the same place as `ashmotv-h3-style-transfer`), the AusBoss
nodes and H3-Video-LoRA-Loader-for-Image. The input pictures of the workflow are placeholders:
pick your own in the two crop nodes.

A video LoRA on an image model is a compatibility filter, not a conversion: results vary with the
pictures and the strength. MiniMax-H3-Image and the LoRA are under the MiniMax H3 Community
License.
