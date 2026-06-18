# Plant Disease Detection Using Deep Learning

## Overview

This project detects plant diseases from leaf images using Deep Learning and Transfer Learning techniques. The models used are ResNet18 and MobileNetV2, developed using PyTorch. MobileNetV2 achieved the best performance and was optimized using quantization.

An interactive web application was built using Gradio for real-time disease prediction.

---

## Features

- Plant disease classification from leaf images
- Transfer Learning using ResNet18 and MobileNetV2
- Model evaluation using Accuracy, Precision, Recall, and F1-Score
- Confusion Matrix and Classification Report
- Model optimization using Quantization
- Gradio-based web application
- Confidence score and prediction explanation

---

## Dataset

**PlantVillage Dataset**

Dataset Link:
https://www.kaggle.com/datasets/emmarex/plantdisease

> Note: The dataset is not included in this repository due to its large size.

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Gradio

---

## Models Used

- ResNet18
- MobileNetV2 (Best Model)
- Quantized MobileNetV2

---

## Results

| Model | Accuracy |
|---------|---------|
| ResNet18 | 91.84% |
| MobileNetV2 | 92.45% |

### Model Size

| Model | Size |
|---------|---------|
| MobileNetV2 | 11.29 MB |
| Quantized MobileNetV2 | 9.36 MB |

---

## How to Run

1. Install the required libraries:

2. Open and run:

3. Launch the Gradio application:

