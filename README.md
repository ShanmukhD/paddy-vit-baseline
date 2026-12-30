# Paddy Doctor - ViT-Base Baseline

Fine-tuned `google/vit-base-patch16-224` on the Kaggle Paddy Disease Classification dataset (10,407 training images, 10 classes; stratified 80/20 split, AMP, AdamW, CosineAnnealingLR).

## Results (6 epochs, val n = 2,082)
- **Accuracy:** 0.9587 | **Macro-F1:** 0.9547 | **Weighted F1:** 0.9586
- **Main confusion:** `tungro` vs. `downy_mildew` (9 `tungro` samples predicted as `downy_mildew`)
- **Files:** `paddy-disease-detection.ipynb`, `metrics.csv` (test distribution verified on 3,469 rows)

## Checkpoint
- **Release:** [v1.0-vit-base](../../releases/tag/v1.0-vit-base) (`vit_paddy_best.pt`)
- **SHA-256:** `a5c0c28f7bf6c4db2f7c3fd441a1cb5215bc6d0102c7c80251d87fe741c9713c`

- **App repo:** [ShanmukhD/paddy-disease](https://github.com/ShanmukhD/paddy-disease)
