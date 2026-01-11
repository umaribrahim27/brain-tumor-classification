# Brain Tumor Detection using Image Classification

This project implements a complete image classification pipeline to detect the presence of tumors in brain MRI images using deep learning.

The focus of the project is on building a clean, reliable workflow rather than achieving clinical-level segmentation accuracy.

---

## Project Overview

- Binary classification: tumor vs no tumor
- Uses transfer learning with a pre-trained ResNet model
- Includes data cleaning, preprocessing, training, evaluation, and visualization
- OpenCV is used for exploratory image processing and heuristic localization

---

## Dataset Structure

data/
├── yes/ # MRI images with tumor
└── no/ # MRI images without tumor


The dataset contains image-level labels only.  
No pixel-level segmentation masks are provided.

---

## Pipeline Summary

1. Dataset loading and inspection  
2. Removal of corrupt images  
3. Orientation standardization (portrait)  
4. Data augmentation and normalization  
5. Model training using transfer learning  
6. Evaluation on a held-out test set  
7. Visualization of predictions  
8. Optional heuristic localization using OpenCV  

---

## Model Choice

A pre-trained ResNet18 model is used instead of training a CNN from scratch.  
This improves generalization and reduces overfitting due to limited data.

---

## Limitations

- The model performs classification only
- Tumor localization is heuristic, not medical segmentation
- No expert-annotated masks are available

---

## Future Work

- Add U-Net-based tumor segmentation (with expert masks)
- Apply Grad-CAM for explainability
- Improve robustness using patient-level splitting

---

## How to Run

1. Install dependencies:
```bash
pip install -r requirements.txt


Author

Muhammad Umar Ibrahim
AIS-S-25
AI in Image and Video Processing
Prof. Thomas DE JAEGER

