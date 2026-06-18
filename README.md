# Handwritten Digit Recognition using CNN and LSTM

## Overview

This project implements and compares two deep learning architectures, **Convolutional Neural Networks (CNN)** and **Long Short-Term Memory Networks (LSTM)**, for handwritten digit recognition using the **MNIST dataset**. The objective is to evaluate the effectiveness of CNNs and RNN-based models on image classification tasks and analyze their performance differences.

---

## Dataset

The project uses the **MNIST Handwritten Digit Dataset**, which consists of grayscale images of handwritten digits from 0 to 9.

### Dataset Details

* Training Images: 60,000
* Testing Images: 10,000
* Image Size: 28 × 28 pixels
* Number of Classes: 10 (Digits 0–9)

---

## Models Implemented

### 1. Convolutional Neural Network (CNN)

Architecture:

* Conv2D (1 → 32)
* ReLU
* MaxPooling
* Conv2D (32 → 64)
* ReLU
* MaxPooling
* Conv2D (64 → 128)
* ReLU
* MaxPooling
* Fully Connected Layer (1152 → 256)
* ReLU
* Output Layer (256 → 10)

### CNN Performance

* Test Accuracy: **99.27%**

---

### 2. Long Short-Term Memory Network (LSTM)

For the LSTM model, each image is treated as a sequence of 28 rows, where each row represents one timestep with 28 features.

Architecture:

* Input Size: 28
* Hidden Size: 128
* Number of Layers: 1
* Fully Connected Layer (128 → 10)

### LSTM Performance

* Test Accuracy: **98.82%**

---

## Results

| Model | Test Accuracy |
| ----- | ------------- |
| CNN   | 99.27%        |
| LSTM  | 98.82%        |

### Performance Comparison

The CNN model achieved higher accuracy compared to the LSTM model. This is because CNNs are specifically designed to capture spatial features and local patterns in images through convolution operations, while LSTMs process the image sequentially and do not explicitly exploit two-dimensional spatial relationships.

---

## Technologies Used

* Python
* PyTorch
* NumPy
* Matplotlib
* Scikit-Learn
* Jupyter Notebook

---

## Key Concepts Covered

* Convolutional Neural Networks (CNN)
* Recurrent Neural Networks (RNN)
* Long Short-Term Memory Networks (LSTM)
* Image Classification
* Cross Entropy Loss
* Adam Optimizer
* Model Evaluation
* Deep Learning with PyTorch

---

## Conclusion

Both CNN and LSTM models achieved excellent performance on the MNIST dataset. However, the CNN model outperformed the LSTM model, demonstrating the effectiveness of convolutional architectures for image recognition tasks. This project highlights the strengths and limitations of both approaches and provides a practical comparison between spatial and sequential deep learning models.

---

## Author

**Yashpriya Dwivedi**
