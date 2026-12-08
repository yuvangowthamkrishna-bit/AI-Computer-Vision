# AI Computer Vision – Waste Image Classification

A deep learning project for classifying waste materials using convolutional neural networks (CNNs), transfer learning and PyTorch.

## Project Overview

This project explores automated waste classification across four material categories:

- Aluminium cans (AluCan)
- Glass
- HDPE milk containers (HDPEM)
- PET plastic

The objective was to compare deep learning architectures, address dataset imbalance and improve classification performance.

## Technologies Used

- Python
- PyTorch
- Torchvision
- Scikit-learn
- OpenCV
- Pandas and NumPy
- Matplotlib
- Jupyter Notebook

## Methodology

- Prepared and analysed 3,100 original labelled images.
- Implemented stratified training, validation and test splits.
- Developed a custom convolutional neural network.
- Applied transfer learning using pretrained ResNet18.
- Addressed class imbalance through image collection and data augmentation.
- Fine-tuned ResNet18 on the balanced training dataset.
- Evaluated performance using accuracy, macro-F1, per-class recall and confusion matrices.

## Model Performance

| Model | Test Accuracy | Macro-F1 |
|---|---:|---:|
| Custom CNN | 83.87% | 0.7295 |
| Pretrained ResNet18 | 92.90% | 0.9146 |
| Fine-tuned ResNet18 | 98.06% | 0.9667 |

Fine-tuning improved test accuracy by 5.16 percentage points compared with the initial ResNet18 model.

## Limitations

Results are specific to the academic test dataset. Further testing is required to establish performance in real-world environments. The minority class has limited test samples.

The notebook requires the original dataset and appropriate environment configuration to reproduce the experiments.

## Academic Context

Completed as part of COMP3420 – Artificial Intelligence for Text and Vision at Macquarie University in 2026.

AI-assisted development was used during implementation and debugging, as documented in the notebook.

## Author

Yuvan Gowtham Krishna

Bachelor of Information Technology – Artificial Intelligence
Macquarie University
