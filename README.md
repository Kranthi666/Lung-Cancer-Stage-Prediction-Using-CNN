# Lung-Cancer-Stage-Prediction-Using-CNN

# Lung Cancer Stages Prediction Using CNN

## Overview

Lung cancer is one of the leading causes of cancer-related deaths worldwide. Early detection and accurate stage classification are essential for improving patient survival rates and treatment outcomes. This project presents a Computer-Aided Diagnosis (CAD) system that utilizes Convolutional Neural Networks (CNNs) to automatically classify lung CT scan images into different lung cancer stages.

The system provides a user-friendly graphical interface developed with Tkinter, allowing users to upload datasets, preprocess images, train a CNN model, evaluate performance, visualize training results, and predict cancer stages from new CT images.

---

## Features

* Lung CT image preprocessing and normalization
* Automatic dataset loading and management
* CNN-based lung cancer stage classification
* Classification into:

  * Normal
  * Stage 1
  * Stage 2
  * Stage 3
* Model training and testing
* Performance evaluation using:

  * Accuracy
  * Precision
  * Recall
  * F1-Score
* Confusion Matrix visualization
* Training Accuracy and Loss Graph
* GUI-based prediction system using Tkinter

---

## Technologies Used

### Programming Language

* Python

### Deep Learning Framework

* TensorFlow / Keras

### Image Processing

* OpenCV

### Machine Learning

* Scikit-Learn

### Visualization

* Matplotlib
* Seaborn

### GUI Development

* Tkinter

### Data Handling

* NumPy
* Pickle

---

## Dataset Structure

The dataset should be organized as follows:

Dataset/
├── Normal/
│ ├── image1.jpg
│ ├── image2.jpg
│ └── ...
├── Stage1/
│ ├── image1.jpg
│ └── ...
├── Stage2/
│ ├── image1.jpg
│ └── ...
└── Stage3/
├── image1.jpg
└── ...

Each folder represents a class label used for training the CNN model.

---

## Methodology

### 1. Dataset Upload

The user selects the dataset directory containing CT scan images categorized by cancer stage.

### 2. Image Preprocessing

* Image loading using OpenCV
* Image resizing to 32 × 32 pixels
* Pixel normalization
* Dataset conversion into NumPy arrays

### 3. Dataset Splitting

* 80% Training Data
* 20% Testing Data

### 4. CNN Model Architecture

The CNN architecture consists of:

* Convolution Layer (32 Filters, 3×3)
* Max Pooling Layer (2×2)
* Convolution Layer (32 Filters, 3×3)
* Max Pooling Layer (2×2)
* Flatten Layer
* Dense Layer (256 Neurons)
* Output Softmax Layer

### 5. Model Training

* Optimizer: Adam
* Loss Function: Categorical Crossentropy
* Epochs: 20
* Batch Size: 32

### 6. Performance Evaluation

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

### 7. Prediction

The trained model predicts the lung cancer stage for a new CT scan image uploaded through the GUI.

---

## Performance Metrics

The following metrics are calculated after testing:

* Accuracy Score
* Precision Score
* Recall Score
* F1 Score

A confusion matrix is also generated to visualize classification performance.

---

## Graphical User Interface

The GUI provides the following options:

1. Upload Lung Cancer Dataset
2. Preprocess Dataset
3. Split Dataset into Train/Test
4. Train CNN Model
5. Display Training Graph
6. Predict Lung Cancer Stage
7. Exit Application

---

## Installation

### Install Required Libraries

```bash
pip install numpy
pip install opencv-python
pip install tensorflow
pip install keras
pip install scikit-learn
pip install matplotlib
pip install seaborn
```

---

## Run Project

```bash
python LungCancerPrediction.py
```

---

## Project Workflow

1. Upload Dataset
2. Preprocess Images
3. Split Training and Testing Data
4. Train CNN Model
5. Evaluate Performance
6. Visualize Results
7. Predict Cancer Stage

---

## Future Enhancements

* Integration of transfer learning models such as ResNet50 and VGG16
* Improved image segmentation techniques
* Support for additional lung cancer stages
* Web-based deployment using Flask or Django
* Enhanced model accuracy using larger datasets
* Explainable AI (XAI) integration for prediction interpretation

---

## Applications

* Computer-Aided Diagnosis (CAD)
* Medical Image Analysis
* Lung Cancer Screening
* Healthcare Decision Support Systems
* Clinical Research

---

## Disclaimer

This project is developed for educational and research purposes only. It should not be used as a replacement for professional medical diagnosis or clinical decision-making.

---

## Author

P.Kranthi Kumar

Embedded Systems & AI Enthusiast
