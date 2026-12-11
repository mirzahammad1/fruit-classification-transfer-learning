![Fruit Classification Transfer Learning](assets/banner.png)

# Fruit Image Classification — Transfer Learning (MobileNetV2)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![TensorFlow / Keras](https://img.shields.io/badge/TensorFlow-MobileNetV2-FF6F00.svg)](https://www.tensorflow.org/)

A multi-class **Computer Vision** image classification pipeline built with **TensorFlow/Keras** and **MobileNetV2 Transfer Learning**, classifying 10 fruit categories using two-stage training (frozen feature extraction followed by low-LR fine-tuning) with data augmentation.

---

## Architecture & Training Pipeline

```mermaid
flowchart LR
    Data["Labeled Fruit Images (data/fruit_dataset/)"] --> Aug["Preprocessing & Augmentation (224x224, Flip, Rotate, Zoom)"]
    Aug --> Base["MobileNetV2 Backbone (ImageNet Pretrained)"]
    Base --> Head["Custom Head (GlobalAvgPool + Dense ReLU + Dropout + Softmax)"]
    Head --> Stage1["Stage 1: Frozen Feature Extraction"]
    Stage1 --> Stage2["Stage 2: Top-Layer Fine-Tuning (Low LR + EarlyStopping)"]
    Stage2 --> Eval["Holdout Test Evaluation & Confusion Matrix"]
```

---

## Project Structure

```text
fruit-classification-transfer-learning/
├── data/
│   └── fruit_dataset/                    # Train / Valid / Test image folders (10 classes)
├── notebooks/
│   └── fruit_transfer_learning.ipynb     # End-to-end training, fine-tuning & inference
├── requirements.txt
├── .gitignore
├── LICENSE                               # MIT License
└── README.md
```

---

## Quick Start

```bash
git clone https://github.com/mirzahammad1/fruit-classification-transfer-learning.git
cd fruit-classification-transfer-learning

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

jupyter notebook notebooks/fruit_transfer_learning.ipynb
```

---

## Training & Evaluation Visuals

### Accuracy & Loss Curves
![Training Curves](assets/training_curves.png)

### Holdout Confusion Matrix
![Confusion Matrix](assets/confusion_matrix.png)

---

## License

This project is licensed under the [MIT License](LICENSE).
