# Tree Bark Classification (15 Species)

Image classification project comparing three CNN transfer-learning models (**EfficientNetV2-S**, **ResNet-50**, and **ConvNeXt-Tiny**) on a 15-species tree bark dataset using TensorFlow / Keras.

## Results (Test Set: 795 images, 53 per species)

| Model | Test Accuracy | Macro-F1 | Notebook |
| :--- | :---: | :---: | :--- |
| **EfficientNetV2-S** | **88.55%** | **0.8838** | [notebooks/EfficientNetV2_S.ipynb](notebooks/EfficientNetV2_S.ipynb) |
| ResNet-50 | 88.30% | 0.8816 | [notebooks/ResNet50.ipynb](notebooks/ResNet50.ipynb) |
| ConvNeXt-Tiny | 87.04% | 0.8703 | [notebooks/ConvNeXt_Tiny.ipynb](notebooks/ConvNeXt_Tiny.ipynb) |

## Dataset Split (5,295 images total)

- Train: 3,705 images (15 classes)
- Validation: 795 images (15 classes)
- Test: 795 images (15 classes × 53 images)

## Structure

- `notebooks/` — Training and evaluation notebooks for all 3 models (run on Google Colab GPU)
- `results/` — Exported per-class and summary evaluation spreadsheets (`.xlsx`)
