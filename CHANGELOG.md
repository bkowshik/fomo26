# Changelog

## 2026-06-12

- Added `nbs/01_brainiac.ipynb`: an end-to-end [BrainIAC](https://github.com/AIM-KannLab/BrainIAC) quickstart — clone the repo, download the pretrained backbone, preprocess a sample brain MRI, extract features, and generate an attention-based saliency map. Steps are documented with markdown sections and inline comments; cell outputs are cleared.
- Exported the saliency visualization to `assets/brainiac_attention_mosaic.png`.
- Note: the quickstart relies on changes that aren't in upstream BrainIAC — you need to create your own fork, push a branch with those changes, and clone it. Here it's the `fomo26` branch of [`bkowshik/BrainIAC`](https://github.com/bkowshik/BrainIAC).

![BrainIAC last-layer ViT attention overlaid on the preprocessed sample MRI, shown as a mosaic sweep](assets/brainiac_attention_mosaic.png)

<!-- BrainIAC's last-layer ViT attention (hot colormap, threshold 0.3) overlaid on the preprocessed sample brain MRI. -->
