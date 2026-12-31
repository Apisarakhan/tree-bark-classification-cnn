# Tree Bark Classification (15 Species)

Image classification project comparing three CNN transfer-learning models (**EfficientNetV2-S**, **ResNet-50**, and **ConvNeXt-Tiny**) on a 15-species Thai tree bark dataset using TensorFlow / Keras.

## Results (Held-Out Test Set: 795 images, 53 per species)

| Model | Input Size | Test Accuracy | Macro-F1 | Notebook |
| :--- | :---: | :---: | :---: | :--- |
| **EfficientNetV2-S** | 384 x 384 | **88.55%** | **0.8838** | [notebooks/EfficientNetV2_S.ipynb](notebooks/EfficientNetV2_S.ipynb) |
| ResNet-50 | 224 x 224 | 88.30% | 0.8816 | [notebooks/ResNet50.ipynb](notebooks/ResNet50.ipynb) |
| ConvNeXt-Tiny | 224 x 224 | 87.04% | 0.8703 | [notebooks/ConvNeXt_Tiny.ipynb](notebooks/ConvNeXt_Tiny.ipynb) |

## Dataset & Training Setup

- **Total images**: 5,295 across 15 tree species
  - Train: 3,705 images
  - Validation: 795 images
  - Held-out Test: 795 images (53 images per species)
- **Training settings**: Adam optimizer, batch size 16, 20 epochs, random seed 42, softmax 15-class head on Google Colab GPU.

## Error Analysis Highlights (EfficientNetV2-S)

- 7 of 15 species (including *Delonix regia*, *Tectona grandis*, and *Streblus asper*) reached **100% test recall (53/53)**.
- Most errors came from visually similar bark textures on the held-out test set:
  - *Pterocarpus macrocarpus* was the hardest class (29/53), often confused with *Lagerstroemia* and *Pterocarpus* species.
  - *Alstonia scholaris* (34/53) was mostly misclassified as *Swietenia macrophylla* (16 cases).
  - *Triplaris cumingiana Fisch* (39/53) was mostly misclassified as *Streblus asper* (14 cases).

## Repository Structure

- `notebooks/`: Full Google Colab training and evaluation notebooks with saved outputs and confusion matrices
- `results/`: Exported summary and per-class evaluation spreadsheets (`.xlsx`)
