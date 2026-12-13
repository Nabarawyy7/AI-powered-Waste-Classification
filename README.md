# AI-Powered Waste Classification

An Introduction to AI course project that classifies images of waste into 20 categories using deep learning in PyTorch. It builds a custom CNN and benchmarks it against a pretrained ResNet-18 fine-tuned with transfer learning.

## Results (test set)
| Model | Accuracy | Macro F1 |
|---|---|---|
| Custom CNN (5 convolutional layers) | 85.50% | 85.62% |
| ResNet-18 (ImageNet weights, fine-tuned) | 88.45% | 88.65% |

## Contents
- `Waste_Classification_Custom_CNN_and_ResNet18.ipynb`: data loading and augmentation, both models, training with early stopping, and evaluation (accuracy, macro F1, classification report, confusion matrix)
- `Project_Report.pdf`: the full project report
- `Project_Presentation.pptx`: the project presentation

## Dataset
The image dataset is not included in this repository because of its size. Download it separately and update the dataset path in the notebook.

## Requirements
Python 3, PyTorch, torchvision, NumPy, Pandas, Matplotlib, Seaborn, and Jupyter.
