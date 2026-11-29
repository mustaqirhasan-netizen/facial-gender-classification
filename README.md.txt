
# Gender Classification Using Face Images
### A Comparative Transfer-Learning Study Using VGG-16 and ResNet-50

## Overview

This research presents a comparative study of two pretrained
Convolutional Neural Network (CNN) architectures, VGG-16 and
ResNet-50, for binary gender classification using facial images.

The study uses transfer learning to adapt ImageNet-pretrained
models to facial image classification.

Both architectures are trained and evaluated under the same
experimental conditions to ensure a fair comparison.

## Research Objectives

- Develop a facial image classification system.
- Apply transfer learning using VGG-16 and ResNet-50.
- Compare the performance of both architectures.
- Evaluate models using standard classification metrics.
- Interpret model predictions using Grad-CAM.

## Models Used

### 1. VGG-16
An ImageNet-pretrained CNN architecture used for facial
feature extraction and binary classification.

### 2. ResNet-50
An ImageNet-pretrained deep residual network that uses
shortcut connections to learn visual representations.

## Dataset

- Total images 1,149
- Classes Male and Female
- Female images 576
- Male images 573
- Image format RGB
- Input resolution 224 × 224 × 3

### Dataset Distribution

 Split  Images 
------
 Training  734 
 Validation  183 
 Testing  232 
 Total  1,149 

The dataset was divided into training, validation and
testing subsets.

## Methodology

1. Dataset preparation
2. Image preprocessing
3. RGB conversion
4. Image resizing to 224 × 224
5. ImageNet-based normalization
6. Data augmentation using horizontal flipping
7. Transfer learning with pretrained CNN models
8. Model training and fine-tuning
9. Performance evaluation
10. Grad-CAM visualization

## Experimental Results

The reported test results are

 Metric  VGG-16  ResNet-50 
---------
 Accuracy  87.93%  93.53% 
 ROC-AUC  0.9449  0.9805 

ResNet-50 achieved better accuracy and ROC-AUC than
VGG-16 in the reported experiment.

Other evaluation measures include precision, recall,
F1-score and confusion matrix analysis.

## Model Explainability

Grad-CAM (Gradient-weighted Class Activation Mapping)
was used to visualize facial image regions that
influenced model predictions.

## Repository Structure

```text
facial-gender-classification
├── README.md
├── requirements.txt
├── .gitignore
├── thesis
├── notebooks
├── src
├── dataset
├── models
├── results
└── docs
```

## Technologies

- Python
- Deep Learning
- Convolutional Neural Networks
- Transfer Learning
- VGG-16
- ResNet-50
- Grad-CAM

Add the exact frameworks and library versions
used in your experiments to requirements.txt.

## Limitations

- The dataset contains a relatively small number of images.
- The classification task uses two predefined classes.
- Demographic information is limited.
- Results should be interpreted within the scope
  of the dataset and experimental conditions.

## Research Paper

The complete thesis paper is available in the
`thesis` directory.

## Author

Md Hasan

Department of Computer Science and
Telecommunication Engineering

Noakhali Science and Technology University

## Acknowledgment

Research conducted under the supervision of
Dr. Md. Kamal Uddin.

The dataset and trained models are available on Google Drive
download:https://drive.google.com/drive/folders/1NCpJ5mdCigiRNt5znJH6p22BPNG7i93E?usp=sharing

