# 🍎 Fruit Image Classification using Transfer Learning

## 📌 Project Overview

This project implements a deep learning model for multi-class fruit image classification using **Transfer Learning with MobileNetV2**.  
Instead of training a convolutional neural network from scratch, a pre-trained model was leveraged to extract high-level visual features and adapt them to the fruit classification task.

The goal was to build an efficient and accurate image classification system capable of identifying fruit categories from unseen images while minimizing training time and computational cost.

---

## 🎯 Objectives

- Build a deep learning image classification system for fruit categories
- Apply **Transfer Learning** using a pre-trained CNN
- Improve generalization through **data augmentation**
- Evaluate model performance using standard classification metrics
- Analyze model errors and limitations

---

## 📊 Dataset

The dataset consists of labeled fruit images organized into class-specific directories.

**Dataset Characteristics**

- Multi-class image classification problem
- Images of different fruit categories
- Dataset split into:
  - Training set
  - Validation set
  - Test set

Each class represents a different fruit category.

---

## 🧠 Model Architecture

The model uses **MobileNetV2** as a pre-trained base network.

### Why MobileNetV2?

- Lightweight and computationally efficient
- High performance for image recognition tasks
- Pre-trained on the **ImageNet dataset**
- Suitable for deployment in resource-constrained environments

### Custom Classification Head

The following layers were added on top of the base model:

- Global Average Pooling Layer
- Dense Layer (ReLU activation)
- Dropout Layer (to reduce overfitting)
- Softmax Output Layer (for multi-class classification)

---

## 🔧 Data Preprocessing

Before training, the following preprocessing steps were applied:

- Image resizing to **224 × 224 pixels**
- Pixel normalization
- Label encoding for multi-class classification

---

## 🔁 Data Augmentation

To improve generalization and reduce overfitting, the following augmentation techniques were applied to the training data:

- Random rotations
- Zoom transformations
- Horizontal flipping
- Width and height shifting

These transformations simulate real-world variations in images.

---

## ⚙️ Training Strategy

The model was trained in two stages:

### Stage 1 – Feature Extraction

- Base MobileNetV2 layers were **frozen**
- Only the custom classification head was trained

### Stage 2 – Fine Tuning

- Top layers of the base model were **unfrozen**
- Model retrained with a **low learning rate**

### Optimization Settings

- Optimizer: **Adam**
- Loss Function: **Categorical Crossentropy**
- Evaluation Metric: **Accuracy**
- EarlyStopping used to prevent overfitting

---

## 📈 Model Evaluation

The model was evaluated using:

- Accuracy
- Classification Report (Precision, Recall, F1-score)
- Confusion Matrix
- Training vs Validation Accuracy Curves
- Training vs Validation Loss Curves

These metrics provide insights into the model's classification performance across all fruit categories.

---

## 🔍 Error Analysis

Some misclassifications occurred due to:

- High visual similarity between fruit classes
- Challenging lighting conditions
- Background interference or partial occlusion

Further improvements could be achieved with additional training data and more advanced architectures.

---

## 🚀 Applications

This project demonstrates how transfer learning can be applied to real-world computer vision problems such as:

- Agricultural automation
- Smart retail systems
- Food quality inspection
- Automated inventory systems

---

## 🛠 Tech Stack

- Python
- TensorFlow / Keras
- MobileNetV2
- NumPy
- Matplotlib
- Scikit-learn