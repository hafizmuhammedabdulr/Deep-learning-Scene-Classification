# README.txt
ENSE 812 — Assignment 6: Deep Learning
Student: Hafiz Muhammad Abdul Rehman

## 1. Project Overview

This project implements deep learning techniques for scene recognition using the 15 Scene Database. All training experiments were conducted on CPU without GPU acceleration.

## 2. Execution Environment

- Operating system: Windows with WSL Ubuntu
- Python: 3.10
- PyTorch: 2.14.1+cpu
- Torchvision: 0.29.2+cpu
- CPU threads: 6
- Random seed: 0
- Training images: 1,500
- Testing images: 2,985
- Number of classes: 15

## 3. How to Run the Project

Install the required dependencies using the provided environment configuration, with compatible CPU versions of PyTorch and Torchvision.

Start the Visdom server using:

    python -m visdom.server

Open the Jupyter notebook using:

    cd code
    jupyter notebook proj6.ipynb

Set the dataset path to the local 15SceneData directory and set use_GPU to False.

Execute the notebook setup cells before running the corresponding training experiments.

Part 0 was evaluated using the original baseline implementation before modifying student_code.py. The submitted student_code.py contains the completed Part 1 and Part 2 implementations.

For Part 2, execute the model initialization, parameter freezing, optimizer configuration and timed training cell. Do not execute both the original and timed training cells, as this would train the model twice.

## 4. Implemented Modifications

### Part 1 — Improved CNN

- Random horizontal flipping with probability 0.5.
- Input normalization using training dataset statistics.
- Three convolutional feature extraction blocks.
- Batch normalization after each feature extraction convolution.
- ReLU activation and max pooling.
- Dropout regularization with probability 0.5.
- Final convolutional classifier with 15 output classes.
- Batch normalization weights initialized to one and biases initialized to zero.

### Part 2 — AlexNet Fine-Tuning

- Used ImageNet-pretrained AlexNet.
- Replaced the original 1,000-class classifier with a 15-class linear layer.
- Initialized new classifier weights with a normal distribution having mean zero and standard deviation 0.01.
- Initialized classifier biases to zero.
- Explicitly froze parameters outside the professor's selected backpropagation depth to reduce unnecessary gradient computation.
- Fine-tuned the last two fully connected layers.
- Preserved the original four-epoch training configuration.

## 5. Experimental Results

Part 0 — Baseline CNN:
- Best reported accuracy: 36.315%
- Epochs: 100
- Parameters: 10,425
- Exact training duration was not recorded.

Part 1 — Improved CNN:
- Best reported accuracy: 67.839%
- Epochs: 100
- Parameters: 39,039
- Estimated CPU training duration: 3.78 minutes
- Accuracy improvement over baseline: 31.524 percentage points.

Part 2 — Fine-Tuned AlexNet:
- Verified best checkpoint accuracy: 87.2362%
- Trainer-returned accuracy: 86.064%
- Epochs: 4
- Total parameters: 57,065,295
- Trainable parameters: 16,842,767
- Frozen parameters: 40,222,528
- Measured CPU training duration: 257.09 seconds (4.28 minutes)
- Correct predictions: 2,604
- Incorrect predictions: 381
- Weighted F1-score: 87.18%

The saved best AlexNet checkpoint was independently evaluated on all 2,985 test images, confirming its recorded accuracy of 87.2362%. The reason for the difference between the trainer-returned accuracy and the checkpoint accuracy has not been established.

Part 1 and Part 2 exceeded their respective accuracy targets of 50% and 80%.

## 6. Extra-Credit Implementations

Five additional visualization and evaluation experiments were implemented in the notebook.

EC1 — Convolutional Filter Visualization

Visualizes all 64 filters from the first convolutional layer of AlexNet in an 8-by-8 grid. These are inherited ImageNet-pretrained filters.

Output: html/ec1_alexnet_filters.png

EC2 — Feature Map Visualization

Visualizes eight activation maps from each of AlexNet's five convolutional layers, producing 40 feature maps.

Output: html/ec2_feature_maps.png

EC3 — Grad-CAM Explainability

Generates class-specific heatmaps and image overlays for six scene categories: bedroom, forest, highway, kitchen, mountain and street.

Output: html/ec3_gradcam.png

EC4 — Confusion Matrix and Classification Metrics

Evaluates all 2,985 test predictions and generates a normalized 15-class confusion matrix, precision, recall, F1-score and class-wise accuracy.

Output: html/ec4_confusion_matrix.png

EC5 — Correct and Incorrect Prediction Analysis

Displays eight correct and eight incorrect predictions with their actual labels, predicted labels and softmax confidence scores. Sampling uses a fixed random seed.

Output: html/ec5_prediction_analysis.png

## 7. How to Run Extra-Credit Experiments

After completing Part 2 training:

1. Load the saved best AlexNet checkpoint from the part2 experiment directory.
2. Set the model to evaluation mode.
3. Execute the checkpoint evaluation cell to collect test predictions and labels.
4. Execute the EC1 through EC5 notebook cells in order.
5. Ensure the visualization output directory points to the project's html directory.

Update any machine-specific dataset, checkpoint and output paths before execution.

The extra-credit experiments do not require retraining. They provide additional interpretability and error analysis without modifying model weights or increasing classification accuracy.

The improved CNN also achieved 2.839 percentage points above the 65% extra-credit accuracy threshold.

## 8. Compatibility and Implementation Notes

A minor compatibility modification was made in utils.py, replacing a tensor view operation with reshape to support non-contiguous tensors in the installed PyTorch version.

The notebook plotting backend was changed to inline for Jupyter compatibility.

The original function signatures and intended training procedures were preserved.

The Part 1 runtime was estimated from checkpoint timestamps because a direct timer was not recorded. The Part 2 runtime was directly measured, including trainer initialization and evaluation.

The Part 1 improvements were evaluated together. Individual accuracy contributions from each architectural or preprocessing modification were not independently measured.

## 9. HTML Report

Open html/index.html in a web browser to view the complete assignment report, including architecture details, mathematical explanations, experimental results, Visdom training graphs, extra-credit visualizations and limitations.

The dataset and large model checkpoints are excluded from the submission package to comply with the submission size limit.
