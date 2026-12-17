# 🌳 Tree Bark Classification (15 Species) — Deep Learning Benchmark

A comparative Computer Vision project classifying **15 tree species from bark images** using Transfer Learning in **TensorFlow / Keras**. Three modern CNN backbones (**EfficientNetV2-S**, **ResNet-50**, and **ConvNeXt-Tiny**) were trained and evaluated on an identical held-out test set of 795 images (`53 images × 15 classes`), with **EfficientNetV2-S achieving 88.55% Test Accuracy (0.8838 Macro-F1)**.

## 📊 Model Benchmark Results (15-Class Test Set · 795 Images)

| Model Architecture | Test Accuracy | Macro-F1 Score | Notebook |
| :--- | :---: | :---: | :--- |
| **EfficientNetV2-S** 🏆 | **88.55%** | **0.8838** | [`notebooks/EfficientNetV2_S.ipynb`](notebooks/EfficientNetV2_S.ipynb) |
| **ResNet-50** | 88.30% | 0.8816 | [`notebooks/ResNet50.ipynb`](notebooks/ResNet50.ipynb) |
| **ConvNeXt-Tiny** | 87.04% | 0.8703 | [`notebooks/ConvNeXt_Tiny.ipynb`](notebooks/ConvNeXt_Tiny.ipynb) |

## 🗂️ Dataset Split (5,295 Images · 15 Species)
- **Training Set:** `3,705` images (15 classes)
- **Validation Set:** `795` images (15 classes)
- **Held-Out Test Set:** `795` images (15 classes × 53 images per species)

## 🛠️ Tech Stack
- **Deep Learning:** TensorFlow · Keras (Transfer Learning: EfficientNetV2-S, ResNet-50, ConvNeXt-Tiny)
- **Evaluation & Reporting:** Scikit-learn (Classification Report, Macro-F1, Confusion Matrix) · Pandas · OpenPyXL · Matplotlib
- **Environment:** Google Colab (GPU)

## 📂 Repository Structure
```text
├── notebooks/
│   ├── EfficientNetV2_S.ipynb    # Best model — 88.55% Test Accuracy
│   ├── ResNet50.ipynb            # 88.30% Test Accuracy
│   └── ConvNeXt_Tiny.ipynb       # 87.04% Test Accuracy
├── results/
│   ├── all_models_summary.xlsx   # Consolidated evaluation metrics
│   ├── efficientnetv2s_results.xlsx
│   └── resnet50_results.xlsx
└── README.md
```

---
Developed by **Apisara Khantaram** — B.S. Computer Science, Kasetsart University Sriracha Campus
