# Brain Tumor Classification Using Saliency-Guided Data Augmentation

## Overview

This project investigates the impact of different data augmentation strategies on brain tumor classification performance in low-data medical imaging scenarios. The primary objective is to improve model generalization by introducing a saliency-guided augmentation framework that leverages model attention maps to generate more informative augmented samples.

The study compares three independent training strategies and evaluates their effectiveness on a brain tumor MRI classification task.

---

## Problem Statement

Deep learning models in medical imaging often suffer from limited training data availability. Conventional augmentation techniques improve dataset diversity but apply transformations uniformly without considering diagnostically important image regions.

This project proposes a saliency-aware augmentation strategy designed to preserve clinically significant regions while improving dataset diversity for more effective model training.

---

## Methodology

### Model A — Baseline Training
- Original dataset only
- No synthetic transformations
- 1120 training images

### Model B — Conventional Data Augmentation
- Random rotation
- Horizontal flipping
- Affine transformations
- Scaling transformations
- 7840 training images

### Model C — Saliency-Guided Augmentation (Proposed Method)
1. Train baseline CNN model  
2. Generate Grad-CAM saliency maps  
3. Identify important image regions  
4. Apply targeted augmentation  
5. Retrain classification model  

---

## Model Architecture

Custom CNN implemented using:
- Convolutional Layers
- Batch Normalization
- ReLU Activation
- Max Pooling
- Dropout
- Fully Connected Classification Layer

Framework:
- PyTorch
- Torchvision

---

## Dataset

Classes:
- Glioma
- Meningioma
- Pituitary Tumor
- No Tumor

Preprocessing:
- Resize to 128 × 128
- Channel conversion
- Tensor normalization

Low-data experiment:
- 20% training data used

---

## Experimental Evaluation

Evaluation seeds:

```python
SEEDS = [42, 123, 456, 789, 2024]
```

Metrics:
- Accuracy
- Macro F1 Score
- Precision
- Recall
- Confusion Matrix

---

## Technology Stack

- Python  
- PyTorch  
- Torchvision  
- NumPy  
- OpenCV  
- Scikit-learn  
- Matplotlib  
- Jupyter Notebook  

---

## Repository Structure

```text
project/
│
├── 463-project.ipynb
├── README.md
├── dataset/
└── outputs/
```

---

## Installation

```bash
git clone https://github.com/TIHAMI19/brain-tumor-classification.git
cd brain-tumor-classification
pip install torch torchvision numpy opencv-python matplotlib scikit-learn pillow
```

---

## Research Significance

This project explores explainability-driven augmentation strategies for improving performance in low-data medical imaging tasks.

---

## Author

Ahmad Nafees Tihami  
Department of Computer Science and Engineering  

---

## License

This project is licensed under the MIT License.
