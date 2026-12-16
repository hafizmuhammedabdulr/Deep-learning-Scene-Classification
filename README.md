# Deep-learning-Scene-Classification
Deep learning for 15-category scene recognition using custom CNNs, AlexNet transfer learning, PyTorch and Grad-CAM, achieving 87.24% test accuracy in checkpoint evaluation.
# Deep Learning Scene Classification

A computer vision project for classifying natural and indoor scenes into 15 categories using Convolutional Neural Networks (CNNs) and transfer learning.

## Project Overview

This project investigates the effectiveness of deep learning for automatic scene recognition by comparing a baseline CNN, an improved custom CNN, and a pretrained AlexNet architecture.

The project also incorporates explainable AI techniques to understand model predictions and learned visual features.

## Technologies Used

- Python
- PyTorch and Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Visdom
- Grad-CAM

## Dataset

The 15 Scene Categories dataset contains 4,485 images across 15 scene categories.

- Training images: 1,500
- Testing images: 2,985
- Number of classes: 15

The dataset is not included in this repository.

## Methodology

### 1. Baseline CNN

Implemented a baseline convolutional neural network to establish initial classification performance.

### 2. Custom CNN

Improved classification performance through:

- Additional convolutional layers
- Batch normalization
- ReLU activation
- Max pooling
- Dropout regularization
- Data augmentation
- Input normalization

### 3. Transfer Learning with AlexNet

Used pretrained AlexNet weights to leverage learned visual representations.

- Replaced the final classification layer for 15 scene categories.
- Froze earlier network layers.
- Fine-tuned selected classifier layers.

## Experimental Results

| Model | Test Accuracy |
|---|---:|
| Baseline CNN | 36.32% |
| Custom CNN | 67.84% |
| Fine-tuned AlexNet | 87.24% |

AlexNet achieved 87.24% accuracy during independent checkpoint evaluation, compared with 86.06% reported by the training routine.

## Training Performance

![Baseline CNN](html/part0_visdom.png)

![Custom CNN](html/part1_visdom.png)

![AlexNet](html/part2_visdom.png)

## Explainable AI and Computer Vision Analysis

### Convolutional Filter Visualization

Visualization of learned visual filters in the pretrained AlexNet architecture.

![Convolutional Filters](html/ec1_alexnet_filters.png)

### Intermediate Feature Maps

Analysis of visual representations across convolutional layers.

![Feature Maps](html/ec2_feature_maps.png)

### Grad-CAM Visualization

Gradient-weighted Class Activation Mapping highlights image regions contributing to model predictions.

![Grad-CAM](html/ec3_gradcam.png)

### Confusion Matrix

Class-level performance evaluation across all 15 scene categories.

![Confusion Matrix](html/ec4_confusion_matrix.png)

### Prediction Analysis

Visualization of correct and incorrect predictions with classification confidence.

![Prediction Analysis](html/ec5_prediction_analysis.png)

## Classification Metrics

| Metric | Score |
|---|---:|
| Accuracy | 87.24% |
| Macro Precision | 86.37% |
| Macro Recall | 86.78% |
| Macro F1-Score | 86.50% |
| Weighted F1-Score | 87.18% |

## Key Skills Demonstrated

- Deep learning and computer vision
- CNN architecture design
- Transfer learning and fine-tuning
- Image preprocessing and augmentation
- Model evaluation
- Explainable artificial intelligence
- Error analysis and visualization

## Limitations and Future Work

- Limited training dataset size.
- Potential performance degradation on unseen environments.
- Further comparison with modern architectures such as ResNet and EfficientNet.
- Additional hyperparameter optimization.

## Project Background

Developed as part of graduate-level Computer Vision coursework at the University of Regina.

## Author

Hafiz Muhammed Abdul Rehman

Master's Student — Software Systems Engineering
