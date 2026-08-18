# Facial Recognition System with Transfer Learning

Facial recognition using transfer learning with pre-trained **ResNet50** and **VGG16** architectures on Keras/TensorFlow, achieving approximately **79–81% accuracy**.

## Overview

- **Transfer learning** — ImageNet pre-trained models are fine-tuned for the facial recognition task.
- **Two backbones compared** — ResNet50 and VGG16 feature extractors with custom classification heads.
- Preprocessing, data augmentation, and evaluation with scikit-learn metrics.

## Structure

```
├── notebooks/
│   └── facial_recognition_transfer_learning.ipynb
└── README.md
```

## Requirements

- `tensorflow` / `keras`
- `numpy`
- `matplotlib`
- `scikit-learn`
- `kagglehub`